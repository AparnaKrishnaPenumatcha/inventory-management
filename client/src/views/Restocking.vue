<template>
  <div class="restocking">
    <div class="page-header">
      <h2>Restocking</h2>
      <p>Allocate your budget to restock items based on demand forecasts.</p>
    </div>

    <!-- Success banner — shown after a successful order placement; includes router-link to Orders tab -->
    <div v-if="orderSuccess" class="success-banner">
      Order placed successfully! Order <strong>{{ orderSuccess.order_number }}</strong> has been submitted.
      <router-link to="/orders" class="banner-link">View in Orders tab</router-link>
    </div>

    <!-- Inline error message for placement failures -->
    <div v-if="orderError" class="error">{{ orderError }}</div>

    <div v-if="loading" class="loading">Loading demand forecasts...</div>
    <div v-else-if="fetchError" class="error">{{ fetchError }}</div>
    <div v-else>
      <!-- Budget card -->
      <div class="card">
        <div class="card-header">
          <span class="card-title">Budget</span>
        </div>
        <div class="budget-section">
          <div class="budget-value">{{ currencySymbol }}{{ budget.toLocaleString() }}</div>
          <div class="slider-container">
            <span class="slider-label">{{ currencySymbol }}0</span>
            <input
              type="range"
              class="budget-slider"
              :min="0"
              :max="50000"
              :step="500"
              v-model.number="budget"
            />
            <span class="slider-label">{{ currencySymbol }}50,000</span>
          </div>
        </div>
      </div>

      <!-- Recommendations card -->
      <div class="card">
        <div class="card-header">
          <span class="card-title">Recommended Items</span>
          <!-- Show how many items fit within the current budget (auto-selection count) -->
          <span class="header-subtitle">{{ autoSelectedCount }} of {{ sortedForecasts.length }} items within budget</span>
        </div>

        <div class="table-container">
          <table>
            <thead>
              <tr>
                <th class="col-check"></th>
                <th class="col-name">Item Name</th>
                <th class="col-sku">SKU</th>
                <th class="col-trend">Trend</th>
                <th class="col-qty">Forecasted Qty</th>
                <th class="col-cost">Unit Cost</th>
                <th class="col-total">Line Total</th>
                <th class="col-lead">Lead Time</th>
              </tr>
            </thead>
            <tbody>
              <tr
                v-for="item in sortedForecasts"
                :key="item.id"
                :class="{ 'row-excluded': !selectedIds[item.id] }"
              >
                <td class="col-check">
                  <input
                    type="checkbox"
                    :checked="!!selectedIds[item.id]"
                    @change="toggleItem(item.id)"
                  />
                </td>
                <td class="col-name">{{ item.item_name }}</td>
                <td class="col-sku"><code>{{ item.item_sku }}</code></td>
                <td class="col-trend">
                  <span :class="['badge', item.trend]">{{ item.trend }}</span>
                </td>
                <td class="col-qty">{{ item.forecasted_demand.toLocaleString() }}</td>
                <td class="col-cost">{{ currencySymbol }}{{ item.unit_cost.toFixed(2) }}</td>
                <!-- Line total = forecasted quantity × unit cost -->
                <td class="col-total">
                  <strong>{{ currencySymbol }}{{ (item.forecasted_demand * item.unit_cost).toLocaleString() }}</strong>
                </td>
                <!-- Lead time in days driven by trend category -->
                <td class="col-lead">{{ LEAD_TIME_DAYS[item.trend] }} days</td>
              </tr>
            </tbody>
          </table>
        </div>

        <!-- Summary bar: selection totals and Place Order action -->
        <div class="summary-bar">
          <div class="summary-text">
            <span class="summary-count">
              {{ selectedItems.length }} item{{ selectedItems.length !== 1 ? 's' : '' }} selected
            </span>
            <span class="summary-sep">·</span>
            <span>Total: <strong>{{ currencySymbol }}{{ selectedTotal.toLocaleString() }}</strong></span>
            <span class="summary-sep">·</span>
            <span>
              Remaining:
              <strong :class="{ 'remaining-negative': remainingBudget < 0 }">
                {{ currencySymbol }}{{ remainingBudget.toLocaleString() }}
              </strong>
            </span>
          </div>
          <!-- Disabled when no items are selected or placement is in progress -->
          <button
            class="btn-primary"
            :disabled="selectedItems.length === 0 || placing"
            @click="placeOrder"
          >
            {{ placing ? 'Placing...' : 'Place Order' }}
          </button>
        </div>
      </div>
    </div>
  </div>
</template>

<script>
import { ref, computed, watch, onMounted } from 'vue'
import { api } from '../api'
import { useI18n } from '../composables/useI18n'

// Lead time (in days) assigned by demand trend category
const LEAD_TIME_DAYS = { increasing: 14, stable: 7, decreasing: 5 }

export default {
  name: 'Restocking',
  setup() {
    const { currentCurrency } = useI18n()

    const currencySymbol = computed(() => {
      return currentCurrency.value === 'JPY' ? '¥' : '$'
    })

    const loading = ref(true)
    const fetchError = ref(null)
    const forecasts = ref([])
    const budget = ref(25000)       // Default starting budget
    const placing = ref(false)      // True while API call is in-flight
    const orderSuccess = ref(null)  // Set to { order_number } on success; null otherwise
    const orderError = ref(null)    // Set to string message on error; null otherwise

    // Items sorted by forecasted_demand descending (highest demand drives highest priority)
    const sortedForecasts = computed(() => {
      return [...forecasts.value].sort((a, b) => b.forecasted_demand - a.forecasted_demand)
    })

    // Greedy auto-selection algorithm:
    //   Walk the sorted list; include an item only if its cost fits within the remaining budget.
    //   This maximises the number of units covered without exceeding the budget.
    const autoSelectedIds = computed(() => {
      let running = 0
      const result = {}
      for (const item of sortedForecasts.value) {
        const cost = item.forecasted_demand * item.unit_cost
        if (running + cost <= budget.value) {
          result[item.id] = true
          running += cost
        }
        // Items that exceed remaining budget are skipped but later items may still fit
      }
      return result
    })

    // How many items the greedy algorithm fits within the current budget
    const autoSelectedCount = computed(() => Object.keys(autoSelectedIds.value).length)

    // User-controlled selection; starts equal to autoSelectedIds and can be overridden via checkboxes
    const selectedIds = ref({})

    // When budget changes, discard any manual overrides and revert to the greedy auto-selection
    watch(budget, () => {
      selectedIds.value = { ...autoSelectedIds.value }
    })

    const toggleItem = (itemId) => {
      // Spread into a new object so Vue detects the reference change and re-renders
      const updated = { ...selectedIds.value }
      updated[itemId] = !updated[itemId]
      selectedIds.value = updated
    }

    const selectedItems = computed(() => {
      return sortedForecasts.value.filter(item => !!selectedIds.value[item.id])
    })

    const selectedTotal = computed(() => {
      return selectedItems.value.reduce((sum, item) => {
        return sum + item.forecasted_demand * item.unit_cost
      }, 0)
    })

    const remainingBudget = computed(() => {
      return budget.value - selectedTotal.value
    })

    const loadForecasts = async () => {
      loading.value = true
      fetchError.value = null
      try {
        forecasts.value = await api.getDemandForecasts()
        // Initialise selection now that data has loaded (autoSelectedIds now reflects real items)
        selectedIds.value = { ...autoSelectedIds.value }
      } catch (err) {
        fetchError.value = 'Failed to load demand forecasts: ' + err.message
        console.error(err)
      } finally {
        loading.value = false
      }
    }

    const placeOrder = async () => {
      if (selectedItems.value.length === 0 || placing.value) return

      placing.value = true
      orderError.value = null
      orderSuccess.value = null

      try {
        const now = new Date()
        const orderNumber = `RST-${Date.now()}`

        // Use the longest lead time among selected items to set the expected delivery date
        const maxLeadTime = Math.max(
          ...selectedItems.value.map(item => LEAD_TIME_DAYS[item.trend])
        )

        const expectedDelivery = new Date(now)
        expectedDelivery.setDate(expectedDelivery.getDate() + maxLeadTime)

        const payload = {
          order_number: orderNumber,
          customer: 'Internal – Factory Restock',
          items: selectedItems.value.map(item => ({
            sku: item.item_sku,
            name: item.item_name,
            quantity: item.forecasted_demand,
            unit_price: item.unit_cost
          })),
          status: 'Restocking',
          order_date: now.toISOString(),
          expected_delivery: expectedDelivery.toISOString(),
          total_value: selectedTotal.value,
          warehouse: 'All',
          category: 'Mixed',
          delivery_lead_time: maxLeadTime
        }

        const created = await api.createRestockingOrder(payload)
        orderSuccess.value = { order_number: created.order_number || orderNumber }

        // Reset to initial state ready for a new ordering cycle;
        // the budget watch will fire and restore selectedIds to the auto-selected set
        budget.value = 25000
      } catch (err) {
        orderError.value = 'Failed to place restocking order: ' + err.message
        console.error(err)
      } finally {
        placing.value = false
      }
    }

    onMounted(loadForecasts)

    return {
      LEAD_TIME_DAYS,
      loading,
      fetchError,
      budget,
      placing,
      orderSuccess,
      orderError,
      sortedForecasts,
      autoSelectedCount,
      selectedIds,
      selectedItems,
      selectedTotal,
      remainingBudget,
      currencySymbol,
      toggleItem,
      placeOrder
    }
  }
}
</script>

<style scoped>
/* Success banner */
.success-banner {
  background: #d1fae5;
  border: 1px solid #6ee7b7;
  color: #065f46;
  padding: 0.875rem 1.25rem;
  border-radius: 8px;
  margin-bottom: 1.25rem;
  font-size: 0.938rem;
}

.banner-link {
  margin-left: 0.75rem;
  color: #065f46;
  font-weight: 600;
  text-decoration: underline;
}

.banner-link:hover {
  color: #047857;
}

/* Budget section inside card */
.budget-section {
  display: flex;
  flex-direction: column;
  align-items: flex-start;
  gap: 0.875rem;
}

/* Large number display matching .stat-value style */
.budget-value {
  font-size: 2.25rem;
  font-weight: 700;
  color: #0f172a;
  letter-spacing: -0.025em;
}

.slider-container {
  display: flex;
  align-items: center;
  gap: 1rem;
  width: 100%;
  max-width: 580px;
}

.slider-label {
  font-size: 0.813rem;
  color: #64748b;
  white-space: nowrap;
}

/* Native range slider with blue accent for thumb and filled track */
.budget-slider {
  flex: 1;
  cursor: pointer;
  accent-color: #2563eb;
  height: 4px;
}

/* Custom thumb for browsers that support -webkit-slider-thumb */
.budget-slider::-webkit-slider-thumb {
  -webkit-appearance: none;
  appearance: none;
  width: 18px;
  height: 18px;
  border-radius: 50%;
  background: #2563eb;
  cursor: pointer;
  border: 2px solid white;
  box-shadow: 0 1px 3px rgba(0, 0, 0, 0.2);
}

.budget-slider::-moz-range-thumb {
  width: 18px;
  height: 18px;
  border-radius: 50%;
  background: #2563eb;
  cursor: pointer;
  border: 2px solid white;
  box-shadow: 0 1px 3px rgba(0, 0, 0, 0.2);
}

/* Header subtitle shown beside the card title */
.header-subtitle {
  font-size: 0.875rem;
  color: #64748b;
}

/* Fixed-width columns for the recommendations table */
.col-check { width: 42px; }
.col-name  { width: 210px; }
.col-sku   { width: 110px; }
.col-trend { width: 110px; }
.col-qty   { width: 130px; }
.col-cost  { width: 110px; }
.col-total { width: 120px; }
.col-lead  { width: 100px; }

/* Rows whose checkbox is unchecked are visually muted to reinforce exclusion */
.row-excluded td {
  opacity: 0.45;
}

/* Summary bar between the table and the Place Order button */
.summary-bar {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-top: 1rem;
  padding-top: 1rem;
  border-top: 1px solid #e2e8f0;
  flex-wrap: wrap;
  gap: 0.75rem;
}

.summary-text {
  display: flex;
  align-items: center;
  gap: 0.5rem;
  font-size: 0.938rem;
  color: #334155;
  flex-wrap: wrap;
}

.summary-count {
  font-weight: 600;
  color: #0f172a;
}

.summary-sep {
  color: #94a3b8;
}

/* Highlight the remaining budget value in red when over-budget */
.remaining-negative {
  color: #dc2626;
}

/* Primary call-to-action button */
.btn-primary {
  background: #2563eb;
  color: white;
  border: none;
  border-radius: 8px;
  padding: 0.625rem 1.5rem;
  font-size: 0.938rem;
  font-weight: 600;
  cursor: pointer;
  transition: background 0.2s ease;
  white-space: nowrap;
}

.btn-primary:hover:not(:disabled) {
  background: #1d4ed8;
}

.btn-primary:disabled {
  background: #94a3b8;
  cursor: not-allowed;
}

/* Monospace style for SKU codes */
code {
  font-family: 'SFMono-Regular', Consolas, 'Liberation Mono', Menlo, monospace;
  font-size: 0.813rem;
  background: #f1f5f9;
  padding: 0.125rem 0.375rem;
  border-radius: 4px;
  color: #475569;
}
</style>
