<script setup>
import { ref } from 'vue'

const produtos = ref([])
const novoProduto = ref('')

function adicionarProduto(){
  const produto = novoProduto.value.trim()

  if(produto !== ''){
    produtos.value.push(produto)
    novoProduto.value = ''
  }
}
function excluirProduto(indiceexcluir){
  produtos.value = produtos.value.filter(function(produto,indice){
    return indice !== indiceexcluir;
  })
}

</script>

<template>
<div class="container">
  <main>
    <h1> Minha lista de produtos </h1>
    <input v-model="novoProduto" type="text" placeholder="Digite o nome do produto">
    <button @click="adicionarProduto">Adicionar</button>

    <ul>
      <li v-for="(produto,indice) in produtos" :key="indice">
        {{ produto }}
        <button @click="excluirProduto(indice)">excluir</button>
      </li>
    </ul>

  </main>


</div>


</template>

<style scoped>
main{
  display: flex;
  justify-content: center;
  align-items: center;
  flex-direction: column;
  gap: 15px;
  margin: 0 auto;
  box-shadow: 0px 12px 25px rgba(0,0,0,0.15);
  border: 1px solid black;
  width: 350px;
  padding: 25px;
  border-radius: 12px 25px;
  background: rgb(230, 212, 151);
}
.container{
  min-height: 100vh;
  display: flex;
  justify-content: center;
  align-items: center;
}
input{
  padding: 12px;
  border-radius: 10px;
  width: 50%;
}
button{
  padding: 12px;
  width: 100px;
  border-radius: 10px;
}
li{
  display: flex;
  align-items: center;
  gap: 28px;
}
</style>
