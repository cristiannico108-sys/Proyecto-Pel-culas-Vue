<script setup>
    const propiedades = defineProps(['titulo']);
    const emit = defineEmits(['onAnadirAFavoritos']);

    function nuevaPeliAFavoritos(){
        console.log("Añadido a favoritos");
        emit('onAnadirAFavoritos');
    }
</script>

<template>
    
    <h2>{{ titulo }}</h2>
    <button @click="nuevaPeliAFavoritos">Añadir a favoritos</button>

</template>

<style></style>