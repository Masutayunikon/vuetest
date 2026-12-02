<script setup lang="ts">
import EvaluationItem from './EvaluationItem.vue'
import DocumentationIcon from './icons/IconDocumentation.vue'
import NumOneIcon from './icons/IconOne.vue'
import NumTwoIcon from './icons/IconTwo.vue'
import NumThreeIcon from './icons/IconThree.vue'
import axios from 'axios'
import {computed, ref} from 'vue'
const userName = ref('')
let activeColor = ref('green')

const person = ref({
  name: '',
  email: '',
  photo: '',
  dob: {
    date: '',
    age: null
  },
  registered: {
    date: '',
    age: null
  }
})


function getUser() {
  axios
      .get('https://randomuser.me/api/')
      .then(function (response) {
        const user = response?.data?.results?.[0];

        if (!user) {
          console.error('Aucun utilisateur trouvé dans la réponse API');
          return;
        }

        if (!user.name || !user.email || !user.picture) {
          console.error('Données utilisateur incomplètes');
          return;
        }

        if (!user.dob?.date || !user.registered?.date) {
          console.error('Dates de naissance ou d’inscription manquantes');
          return;
        }

        if (
            isNaN(new Date(user.dob.date).getTime()) ||
            isNaN(new Date(user.registered.date).getTime())
        ) {
          console.error('Dates invalides');
          return;
        }

        person.value.name =
            `${user.name.title} ${user.name.first} ${user.name.last}`;

        person.value.email = user.email;
        person.value.photo = user.picture.thumbnail;

        person.value.dob = user.dob;
        person.value.registered = user.registered;
      })
      .catch(function (error) {
        console.error('Erreur lors de la récupération du profil :', error);
      });
}

const ageOfRegistered = computed(() => {
  const dob = person.value?.dob?.date;
  const registered = person.value?.registered?.date;

  if (!dob || !registered) return null;

  const birth = new Date(dob);
  const registration = new Date(registered);

  if (
      isNaN(birth.getTime()) ||
      isNaN(registration.getTime())
  ) return null;

  if (registration < birth) return null;

  let age = registration.getFullYear() - birth.getFullYear();

  const birthdayNotPassed =
      registration.getMonth() < birth.getMonth() ||
      (
          registration.getMonth() === birth.getMonth() &&
          registration.getDate() < birth.getDate()
      );

  if (birthdayNotPassed) age--;

  return age;
});

</script>

<template>
  <EvaluationItem>
    <template #icon>
      <DocumentationIcon />
    </template>
    <template #heading>Présentation</template>

    Vous trouverez ci-dessous une liste de tâches de difficultés croissantes, afin d'évaluer votre maitrise de : <u>Javascript, HTML, CSS et VueJS</u>.<br/>
    <br/>    

  </EvaluationItem>

  <EvaluationItem>
    <template #icon >
      <NumOneIcon class="icon"/>
    </template>
    <template #heading>Chargement dynamique</template>

    Votre première mission sera de modifier dynamiquement les 4 mots soulignés de la présentation ci-dessus, en utilisant le langage ou la technologie dont elle porte le nom.<br/>
    <i>Exemple: Le mot 'CSS' devra avoir un attribut, comme sa couleur, modifié en CSS. 'VueJS' sera chargé depuis une variable reactive. Etc.</i><br/>
    <b>Faites preuve d'imagination et montrez que vous maitrisez chaque sujet.</b>

  </EvaluationItem>

  <EvaluationItem>
    <template #icon>
      <NumTwoIcon class="icon"/>
    </template>
    <template #heading>Débogage Javascript</template>
    Ici, il y a un bogue qui empêche d'afficher le nom d'une personne. Vous devez comprendre le résultat de la requête et corriger ce bogue. <br/>
    En bonus, vous devrez afficher l'email et l'image au format vignette de la personne.<br/>
    <button variant="primary" v-on:click="getUser">Obtenir un nom</button>
    <br/>
    <p :style="{color: activeColor}"> {{ person.name }} </p>
  </EvaluationItem>

  <EvaluationItem>
    <template #icon>
      <NumThreeIcon class="icon"/>
    </template>
    <template #heading>Actualiser le résultat</template>
    D'abord, le numéro de cette étape devrait être un 3, donc à vous de corriger ça !<br/>
    Ensuite, vous devrez créer une propriété Computed, qui calcule et actualise l'age qu'avait la personne ci-dessus, lors de son inscription.<br/>
    <div v-if="ageOfRegistered != null" class="age">
      Son age à l'inscription était {{ ageOfRegistered }} ans.
    </div>
    <br/>
  </EvaluationItem>

</template>

<style scoped>
.icon{
  width: 24px;
  height: 24px;
}
.age{
  color: blue;
}
</style>