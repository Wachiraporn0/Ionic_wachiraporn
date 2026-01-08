<template>
  <ion-card class="product-card">
    <img :src="product.image" class="product-image" />
    <ion-card-header>
      <ion-card-title class="product-title">{{ product.name }}</ion-card-title>
      <ion-card-subtitle class="product-price">ราคา {{ product.price }} บาท</ion-card-subtitle>
    </ion-card-header>
    <ion-card-content>
      <ion-button expand="block" color="primary">ดูรายละเอียด</ion-button>
    </ion-card-content>
  </ion-card>
</template>

<script setup>
import { IonCard, IonCardHeader, IonCardTitle, IonCardSubtitle, IonCardContent, IonButton } from '@ionic/vue';

defineProps({
  product: {
    type: Object,
    required: true
  }
});
</script>

<style scoped>
.product-card {
  margin-bottom: 15px;
  border-radius: 12px;
  box-shadow: 0 4px 6px rgba(0, 0, 0, 0.1);
}
.product-image {
  width: 100%;
  height: 200px;
  object-fit: cover;
}
.product-title {
  font-size: 1.1rem;
  font-weight: bold;
}
.product-price {
  color: #2dd36f;
  font-weight: bold;
}
</style>