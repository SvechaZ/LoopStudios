<script setup>
import Creation from './components/Creation.vue';
import Feature from './components/Feature.vue';
import Footer from './components/Footer.vue';
import Navbar from './components/Navbar.vue';
import {ref} from "vue";

//Menu:About,Careers,Events,Products,Supports

const menuItems = ref([
  {name:'About', link:'#'},
  {name:'Careers', link:'#'},
  {name:'Events', link:'#'},
  {name:'Products', link:'#'},
  {name:'Supports', link:'#'}
])


</script>

<template>
    <Navbar :menu-items="menuItems"/>
    <Feature/>
    <Creation/>
    <Footer/>
</template>

<style scoped>

</style>
