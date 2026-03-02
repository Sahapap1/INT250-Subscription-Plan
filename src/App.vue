<script setup>
import SubscriptionCard from './components/SubscriptionCard.vue';


</script>

<template>
  <div class="bg-gray-800 h-screen w-screen">
    <div class="flex justify-center pt-20 gap-8">
      <SubscriptionCard header="BASIC" storage="100GB" price="$1.99/month"/>
      <SubscriptionCard header="STANDARD"  storage="200GB" price="$3.99/month" :active="true"/>
      <SubscriptionCard header="PREMIUM"  storage="2TB" price="$8.99/month"/>
    </div>
  </div>
</template>

<style scoped></style>
