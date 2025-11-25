<template>
  <div class="q-pa-md" style="max-width: 450px; margin: auto">

    <q-card>

      <q-card-section>
        <div class="text-h6">Conversión de Monedas</div>
      </q-card-section>

      <q-card-section>

        <q-input
          v-model="amount"
          type="number"
          label="Monto a convertir"
          filled
        />

        <div class="row q-col-gutter-md q-mt-md">
          <div class="col">
            <q-select
              v-model="from"
              :options="currencyOptions"
              label="Desde"
              filled
              option-label="label"
              option-value="value"
              emit-value
              map-options
            />
          </div>
          <div class="col">
            <q-select
              v-model="to"
              :options="currencyOptions"
              label="Hacia"
              filled
              option-label="label"
              option-value="value"
              emit-value
              map-options
            />
          </div>
        </div>

        <q-btn
          icon="swap_horiz"
          round
          color="primary"
          class="q-mt-md q-mb-md"
          @click="swapCurrencies"
        />

        <q-btn
          color="primary"
          label="Convertir"
          class="full-width"
          @click="convert"
        />
      </q-card-section>

      <q-separator />

      <q-card-section>
        <div v-if="result" class="text-subtitle1">
          <b>{{ result }}</b>
        </div>

        <div v-if="errorMsg" class="text-negative">
          {{ errorMsg }}
        </div>
      </q-card-section>

    </q-card>

  </div>
</template>

<script>
export default {
  name: 'ConversorMonedas',

  data() {
    return {
      amount: null,
      from: null,
      to: null,
      currencies: {},
      result: "",
      errorMsg: ""
    }
  },

  computed: {
    currencyOptions() {
      return Object.keys(this.currencies).map(key => ({
        label: `${key} - ${this.currencies[key]}`,
        value: key
      }))
    }
  },

  methods: {
    async loadCurrencies() {
      try {
        const res = await fetch("https://api.frankfurter.app/currencies")
        this.currencies = await res.json()
      } catch {
        this.errorMsg = "Error al cargar monedas."
      }
    },

    swapCurrencies() {
      const temp = this.from
      this.from = this.to
      this.to = temp
    },

    async convert() {
      this.errorMsg = ""
      this.result = ""

      if (!this.amount || this.amount <= 0)
        return (this.errorMsg = "Ingrese un monto válido.")

      if (!this.from || !this.to)
        return (this.errorMsg = "Seleccione ambas monedas.")

      const url = `https://api.frankfurter.app/latest?amount=${this.amount}&from=${this.from}&to=${this.to}`
      const res = await fetch(url)
      const data = await res.json()

      this.result = `${this.amount} ${this.from} equivalen a ${data.rates[this.to]} ${this.to}`
    }
  },

  mounted() {
    this.loadCurrencies()
  }
}
</script>
