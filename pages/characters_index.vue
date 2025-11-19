<!-- pages/characters_index.vue -->
<template>
  <div class="container">
   <HeaderView />
   <h3 style="margin-top: 15px">Characters Information</h3>
     <p>This section presents information about characters</p>
   <ul>
     <ContentList path="/characters" v-slot="{ list }">
        <li v-for="character in list" :key="character._path">
         <NuxtLink :to="character._path">{{ character.name }}</NuxtLink>
        </li>
      </ContentList>
   </ul>
   <FooterView />
 </div>
</template>
