<!-- pages/illustrators_index.vue -->
<template>
  <div class="container">
   <HeaderView />
   <h3 style="margin-top: 15px">Illustrators Information</h3>
     <p>This section presents information about illustrators</p>
   <ul>
     <ContentList path="/illustrators" v-slot="{ list }">
        <li v-for="author in list" :key="author._path">
         <NuxtLink :to="author._path">{{ author.name }}</NuxtLink>
        </li>
      </ContentList>
   </ul>
   <FooterView />
 </div>
</template>
