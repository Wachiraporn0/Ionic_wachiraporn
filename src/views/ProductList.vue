<template>
  <ion-page>
    <ion-header>
      <ion-toolbar color="primary">
        <ion-title>รายการสินค้า</ion-title>
      </ion-toolbar>
    </ion-header>

    <ion-content class="ion-padding">
      <ion-grid>
        <ion-row>
          <ion-col size="12" size-md="6" v-for="item in products" :key="item.id">
            <ProductCard :product="item" />
          </ion-col>
        </ion-row>
      </ion-grid>
    </ion-content>
  </ion-page>
</template>

<script setup>
import { IonPage, IonHeader, IonToolbar, IonTitle, IonContent, IonGrid, IonRow, IonCol } from '@ionic/vue';
import { ref } from 'vue';
import ProductCard from './ProductCard.vue';

// ข้อมูลจำลอง (Mock Data) ตามในรูปตัวอย่าง
const products = ref([
  {
    id: 1,
    name: 'กระเป๋าผ้าลายแมวเท่ๆ',
    price: 150,
    image: 'https://images.unsplash.com/photo-1544816155-12df9643f363?q=80&w=1000' // สามารถเปลี่ยน URL รูปภาพได้
  },
  {
    id: 2,
    name: 'เสื้อยืดลายแมว',
    price: 290,
    image: 'https://images.unsplash.com/photo-1521572163474-6864f9cf17ab?q=80&w=1000'
  }
]);
</script>

<style scoped>
/* ปรับแต่งพื้นหลังให้ดูสบายตาแบบในตัวอย่าง */
ion-content {
  --background: #f4f4f4;
}
</style>