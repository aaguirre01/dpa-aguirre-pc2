<template>
  <q-page padding>
    <ConversorMonedas />
  </q-page>
</template>

<script>
import ConversorMonedas from 'src/components/ConversorMonedas.vue'

export default {
  name: 'ConversorPage',

  components: {
    ConversorMonedas
  }
}
</script>
