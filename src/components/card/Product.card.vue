<template>
    <article>
        <h1>{{ product?.title }}</h1>
        <p>{{ product?.description }}</p>
        <p>Preço: R$: {{ product?.price.toFixed(2).replace('.', ',')}}</p>
        <button @click="addItem(product!)">Adicionar ao Carrinho</button>
    </article>
</template>

<script lang="ts">
import type { Product } from '@/model/product.model';
import { defineComponent } from 'vue'
import { a } from 'vue-router/dist/index-DFCq6eJK.js';
export default defineComponent({
    props: {
        product: {
            type: Object as () => Product           
        }
    },
    emits: ["onClick"],
    methods: {
        addItem(product: Product) {
            this.$emit("onClick", product)
        }
    }
})  
</script>