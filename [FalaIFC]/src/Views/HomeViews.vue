<script setup>
import { ref, watch } from 'vue'

// Curso selecionado
const cursoSelecionado = ref(null)

// Atualiza classe do body quando o curso muda
watch(cursoSelecionado, (novoCurso) => {
  document.body.className = ''

  if (novoCurso === 'informatica') {
    document.body.classList.add('informatica')
  } else if (novoCurso === 'quimica') {
    document.body.classList.add('quimica')
  } else if (novoCurso === 'agropecuaria') {
    document.body.classList.add('agropecuaria')
  }
})

</script>

<template>

  <div class="container">

    <div class="txt">    <h1>Escolha seu curso</h1>
    <ul class="cursos">
      <!-- Curso Informática -->
       <RouterLink to="/informatica"  @click="cursoSelecionado = 'informatica'">
      <li class="info">
       Informática
            </li>
</RouterLink>
<!-- Curso Química -->
<RouterLink to="/Quimica" @click="cursoSelecionado = 'quimica'">
           <li class="quimi">

          Química
            </li>
</RouterLink>
      <!-- Curso Agropecuária -->
            <RouterLink to="/agropecuaria" @click="cursoSelecionado = 'agropecuaria'">
      <li class="agro" >
   Agropecuária
      </li>
      </RouterLink>
    </ul>
</div>

    <div class="circleFunfo"></div>

  </div>
</template>

<style scoped>

.container {
  text-align: center;
  padding: 2rem;


}

.txt{
  border: 3px solid #fff;
  background-color: #444;
  padding: 3vw 50px 9vw 60px;

  backdrop-filter: blur(20px);
  box-shadow: 0 0 30px rgba(#fff, #fff, #fff, .5);
  justify-content: center;
  color: antiquewhite;

  margin: 8vw;
  border-radius: 25px;
  margin-top: 90px;

}

ul.cursos {
  list-style: none;
  display: flex;
  justify-content: center;
  gap: 2rem;

  margin-top: 2rem;
}

li {
  padding: 1rem 2rem;
  background: #333;
  border-radius: 10px;
  color: white;
  text-decoration: none;

  cursor: pointer;
  transition: background 0.3s;
}

li:hover {
  border: 2px solid #fff;

}


</style>
