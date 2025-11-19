<!-- pages/characters/[...slug].vue -->
<template>
  <div class="container">
   <HeaderView />
   <div class="row">
<ContentDoc v-slot="{doc}">
  <div class="three columns">
    <img 
  class="u-max-full-width" 
  :src="doc.image ? '/images/' + doc.image : '/images/default.png'" 
  :alt="doc.name"
>
  </div>
  <div class="six columns">
    <h4>{{ doc.name }}</h4>
  <p v-if="doc.alias">Alias: {{ doc.alias }}</p>
  <p v-if="doc.gender">Gender: {{ doc.gender }}</p>
  <p v-if="doc.role">Role: {{ doc.role }}</p>
  <p v-if="doc['powers or abilities']">Powers/Abilities: {{ doc['powers or abilities'] }}</p>
    
    <h5>Personality</h5>
    <p>{{ doc.personality }}</p>

    <h5>Comics</h5>
    <ul>
      <li v-for="(comic, index) in doc.comic" :key="doc.comicId[index]">
        <NuxtLink :to="'/comics/' + doc.comicId[index]">
          {{ comic }}
        </NuxtLink>
      </li>
    </ul>

            <h5>Description</h5>
    <ContentRenderer :value="doc" />
  </div>
</ContentDoc>
   </div>
   <utteranc/>
   <FooterView />
 </div>
</template>