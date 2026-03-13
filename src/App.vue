<script lang="ts">

import { Product } from './model/product.model'
import ProductCard from './components/card/Product.card.vue'
import { Cart } from './model/cart.model';

export default {
  data() {
    return {
      cart: new Cart(),
      products: [
        new Product('Camiseta', 'Camiseta de algodão', 29.99, 0.1),
        new Product('Calça Jeans', 'Calça jeans azul', 79.99, 0.2)
      ]
    }
  },
  methods: {
    addItem(product: Product) {
      const existeItem  = this.cart.list.some((item) => item.product.title === product.title)

      if (existeItem) {
        this.cart.list.map((item) => {

        if (item.product.title === product.title) {
          item.quantity += 1
          return item
        } else {
          return item
        }
      })
      this.cart.total += 1
      } else {
        this.cart.list.push({ product, quantity: 1 })
        this.cart.total += 1
      } 
      
        
    },
    removeItem() {
      this.cart.total -= 1
    }
  },
  components: { ProductCard }
}

</script>

<template>
    <main>

      <div v-for="product in products">
        <ProductCard :product="product" @onClick="addItem(product)"/>
      </div> 

    </main>
    <div>
      <h1>Carrinho</h1>
      <div v-for="item in cart.list">
        <h1>{{ item.product.title }}</h1>
        <p>Quantidade: {{ item.quantity }}</p>
      </div>
      <p>Total: {{  cart.total }}</p>
    </div>
</template>
