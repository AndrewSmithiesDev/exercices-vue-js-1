<!-- Exercice 6 et 7 -->

<template>

<button @click="handleClick">{{ label }} cliqué {{ count }} fois</button>

</template>


<script setup>
import { ref } from 'vue'

const count = ref(0)

defineProps(['label'])

// Exercice 8
const emit = defineEmits(['counter-clicked'])

function handleClick() {
    count.value++
    emit('counter-clicked')
}

</script>

