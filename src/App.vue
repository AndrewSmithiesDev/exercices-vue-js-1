<template>
  <h2>Exercice 1 : Afficher et modifier du texte</h2>
  <h1>{{ message }}</h1>
  <button @click="changeMessage()">Changer le message</button>
  <br /><br />

  <h2>Exercice 2 : Gérer une liste d'éléments</h2>
  <input type="text" v-model="newTodoText" />
  <button @click="addTodo">Add Todo</button>
  <ul>
    <li v-for="todo in todos" :key="todo.id">
      {{ todo.text }}
    </li>
  </ul>
  <br />

  <h2>Exercice 3 : Gérer les classes CSS de manière dynamique</h2>
  <p :class="{ active: isActive, error: isError }">Ceci est un paragraphe</p>
  <button @click="isError = false, isActive = true">Activer le paragraphe</button>
  <button @click="isActive = false, isError = true">Mettre le paragraphe en erreur</button>
  <br /><br />

  <h2>Exercice 4 : Manipuler des propriétés de style</h2>
  <div :style="{ color: color, fontSize: fontSize + 'px' }">Changer mes styles</div>
  <br />
  <button @click="color = 'lightblue'">Color</button>
  <button @click="fontSize += 5">Font size</button>
  <br /><br />

  <h2>Exercice 5 : Afficher du contenu de manière conditionnelle</h2>
  <h3 v-if="isLoggedIn">Bienvenue !</h3>
  <h3 v-else>Veuillez vous connecter.</h3>
  <button @click="toggleLogIn">Log In / Out</button>
  <br><br>

  <h2>Exercice 6 : Créer un composant réutilisable</h2>
  <span>+</span>
  <h2>Exercice 7 : Passer des données entre les composants (Props)</h2>
  <ButtonCounter label="Button A"/>
  <ButtonCounter label="Button B"/>
  <ButtonCounter label="Button C"/>
  <br><br>

<h2>Exercice 8 : Émettre des événements personnalisés ( emits )</h2>
<ButtonCounter label="Button D" @counter-clicked="incrementParentCounter()"/>
<br><br>

<h2>Exercice 9 : Utiliser des propriétés calculées ( computed )</h2>
<div>
  <ul>
    <li v-for="(item, index) in items" :key="index">
     Item : {{ index + 1 }} - Price : {{ item.price }}€, Quantity : {{ item.quantity }}, Total Price : {{ item.quantity * item.price }} 
     <button @click="addQuantity(item)">+1</button>
     <button @click="reduceQuantity(item)">-1</button>
     <br><br>
    </li>
  </ul>
  <span>Total : {{ totalPrice }}€</span>
</div>
<br>

<h2>Exercice 10 : Gérer des formulaires et des événements avancés</h2>
<input type="text"  v-model.lazy="message2"><br>
<span>{{ message2 }}</span><br>
<input type="number" v-model.number="message2">
<br>
<form @submit.prevent="onSubmit">
  <button type="submit">Submit</button>
</form>
</template>

<script setup>
import { ref, computed } from 'vue'
import ButtonCounter from './ButtonCounter.vue';

// Exercice 1

let message = ref('Bonjour le monde de Vue.js !')

function changeMessage(){  
  message.value = 'Le message a été changé !';
}

//Exercice 2

const newTodoText = ref('')
const todos = ref([
  { id: 1, text: 'Apprendre Vue' },
  { id: 2, text: 'Créer un projet' },
])

function addTodo(todo) {
  todos.value.push({ id: todos.value.length+1, text: newTodoText.value })
}

//Exercice 3
const isActive = ref(false)

const isError = ref(false)


//Exercice 4
const color = ref('green')
const fontSize = ref(20)

//Exercice 5
const isLoggedIn = ref(false)

function toggleLogIn() {
  isLoggedIn.value = !isLoggedIn.value
}

//Exercice 8
const parentCounter = ref(0)

function incrementParentCounter() {
  parentCounter.value++
}

// Exercice 9
const items = ref([
  {
    price: 10,
    quantity: 2
  },
  {
    price: 5,
    quantity: 4
  },
])

const totalPrice = computed(() => {
  let sum = 0;
  items.value.forEach(item => {
    sum += item.price * item.quantity
  });
  return sum;
})

function addQuantity (item) {
  item.quantity++
}
function reduceQuantity (item) {
  if (item.quantity > 0) {
  item.quantity--
  }
}

//Exercice 10
let message2 = ref('')

function onSubmit () {
  console.log('Form submitted');
}

</script>

<style scoped>
/* Exercice 3 */
.active {
  color: blue;
}

.error {
  color: red;
}
</style>
