<script setup>
// const { data, error, pending } = await useFetch('/api/ninja?name=mario', {
//   method: 'post', body: {
//     age: 30
//   }
// })
const { data, error, pending } = await useFetch('/api/currency/GBP', {
  credentials: 'include'
})
</script>

<template>
  <div>
    <h1>this is about page.</h1>

    <p>{{ data }}</p>
    <p>{{ error }}</p>
    <p>{{ loading }}</p>
  </div>
</template>
