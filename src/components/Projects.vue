<template>
  <div class="section-projects">

    <div class="card-projects">
      <div class="projects-title">
        <h3>Proyectos</h3>
      </div>
      <div class="cards">
        <Card title="Scraper" text="Aplicación que recopila listado de perfumes de diferentes webs mediante un escrapeo y las muestra en un solo listado
       con diferentes filtros como por tienda, genero, precio. Esos mismo perfumes se comparan en precio según tienda visualizando
        los precios de cada tienda en una tabla. Al registrarte en la aplición se puedes guardar en una lista de favoritos los
         perfumes que te gusten para mas adelante poder verlos." 
         path-img-phone="./src/assets/phone.png"
         path-img-laptop="./src/assets/laptop.png"
         link-github="https://www.google.es"
         link-web="https://www.youtube.es"
         :tags="['PHP','Symfony','Javascript', 'Node', 'Vue','Mysql']"></Card>
        <Card title="Fichaje"
          text="Sistema de fichaje de entrada y salida de puesto laboral mediante escaneo qr, registrando entradas y salidas de los usuarios."
          path-img-phone="./src/assets/phone.png"
         path-img-laptop="./src/assets/laptop.png"
         link-github=""
         link-web=""
          :tags="['Spring', 'Vue', 'Mysql']"></Card>

        <Card title="Turia jardin" text="Web tipo escaparate de negocio de poda y jardineria con SEO y blog."
        path-img-phone="./src/assets/phone.png"
         path-img-laptop="./src/assets/laptop.png"
         link-github=""
         link-web=""
        :tags="['Javascript', 'CSS']"></Card>
      </div>
    </div>
  </div>
</template>

<script>

import Card from "./Card.vue";

export default {
  name: 'Projects',
  components: {
    Card
  },

  data() {
    return {

    }
  },

  methods: {

  },

  mounted() {

  }
}
</script>

<style scoped>
.section-projects {
  padding: 80px;
}

.projects-title {
  background-color: var(--surface);
  border: solid;
  border-color: var(--boder);
  border-radius: 15px;
  padding: 10px;
  top: -30px;
  right: 250px;
  position: absolute;
  height: fit-content;
  width: fit-content;
  box-shadow: 5px 12px;
  font-size: x-large;
  background-color: #ffffff;

}

.card-projects {

  background-color: var(--accent);
  border: solid;
  border-radius: 30px;

  position: relative;
}

.cards {
  display: flex;
  flex-direction: column;
  padding: 80px;
  gap: 30px;
}


@media (max-width: 1024px) {

  .section-projects {
    padding: 15px;
  }

  .cards {

    padding: 15px;

  }



}


@media (max-width: 768px) {
  .section-projects {
    padding: 10px;
  }

  .cards {

    padding: 10px;

  }


  .projects-title {

    top: -30px;
    right: 150px;

  }

}
</style>