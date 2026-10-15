<template>
    <div class="header">

        <!-- LOGO -->

        <div><img src="../assets/Code.png" alt="Logo"></div>

        <!-- NAV-BAR -->

        <div class="nav-bar">
            <ul>
                <li><a href="#inicio">Inicio</a></li>
                <li><a href="#sobre_mi">Sobre mí</a></li>
                <li><a href="#tecnologias">Tecnologías</a></li>
                <li><a href="#proyectos">Proyectos</a></li>
                <li><a href="#contacto">Contacto</a></li>
            </ul>
        </div>

        <!-- DESCARGA CV -->

        <div class="section-download-cv"><Button class="btn-cv" button-text="Descargar CV" :icon_path=icon_path
                @init-button="downloadCV"></Button></div>

        <!-- NAV-BAR-PHONE -->

        <div class="menu-phone">
            <button id="btn-nav-phone" class="nav-phone" @click="desplegarMenuPhone">
                <img src="../assets/sandwich.png" alt="sandwich">
            </button>

            <div id="menu-desplegable" class="menu-desplegable" :class="[desplegable ? 'activado' : 'desactivado']">
                <ul>
                    <li><a href="#inicio" @click="desplegable = false">Inicio</a></li>
                    <li><a href="#sobre_mi"  @click="desplegable = false">Sobre mí</a></li>
                    <li><a href="#tecnologias" @click="desplegable = false">Tecnologías</a></li>
                    <li><a href="#proyectos" @click="desplegable = false">Proyectos</a></li>
                    <li><a href="#contacto" @click="desplegable = false">Contacto</a></li>
                    <li><a :href=downloadPath download  @click="desplegable = false">Descargar CV <img :src=icon_path alt="icon"></a></li>
                </ul>
            </div>
        </div>
    </div>
</template>

<script>
import Button from "./Button.vue";

export default {
    name: 'Header',
    components: {
        Button
    },

    data() {
        return {
            desplegable: false,
            icon_path: '../src/assets/Download.svg',
            downloadPath: '../src/assets/cv.pdf'
        }
    },

    methods: {


        desplegarMenuPhone() {
            if (this.desplegable) {
                this.desplegable = false;

                console.log(this.desplegable);
            }
            else {
                this.desplegable = true;
                console.log(this.desplegable);
            }
        },

        /* DESCARGAR CURRICULUM */

        downloadCV(init) {
            console.log(init);
            let resultConfirm = confirm("Descargar curriculum");
            if (resultConfirm) {
                const enlace = document.createElement("a");
                enlace.href = this.downloadPath;
                enlace.download = "Toni_Tirado_CV.pdf";
                enlace.click();
            }
        }

    },

    mounted() {


        /* MANEJA CLICK CUANDO EL MENU DE MOVIL ESTÁ DESPLEGADO HACIENDO QUE SE PLIEGUE SI SE CLICKA FUERA DE EL*/
        
        const menu = document.querySelector('#menu-desplegable');
        const btn = document.querySelector('#btn-nav-phone');

        document.addEventListener('click', ev => {

            if (!menu.contains(ev.target) && !btn.contains(ev.target) && this.desplegable) {
                this.desplegable = false;
            }
        })

    }
}
</script>

<style scoped>
.header {
    display: flex;
    width: 100%;
    background-color: transparent;
    align-items: center;
    justify-content: space-around;
    padding: 10px 0px 10px 0px;
    box-sizing: border-box;
    position: relative;
}


.header ul {
    display: flex;
    list-style: none;
    gap: 80px;
}

.header ul a {
    color: black;
    text-decoration: none;
    font-weight: bold;
}

.header ul a:hover {
    color: rgb(42, 105, 105);
    text-decoration: underline;
}

.menu-phone,
.nav-phone {
    display: none;
}


.menu-desplegable {
    display: none;
    position: absolute;
    top: 100%;
    left: 0;
    background-color: rgba(255, 228, 196, 0.936);
    width: 100%;
    transition: all 1s;
    overflow: hidden;
}



.menu-desplegable ul li {
    border-bottom: solid 1px var(--border);
    width: 100%;
    text-align: center;
   

}


.menu-desplegable ul li a {
    align-items: center;
    display: flex;
    justify-content: center;
    width: 100%;
     padding: 30px;
     

}


.menu-desplegable ul li:hover {
    background-color: rgb(255, 228, 196);
}

.menu-desplegable ul {
    display: flex;
    flex-direction: column;
    justify-content: center;
    align-items: center;

    gap: 0;

}

.btn-cv {

    font-weight: 600;
}

@media (max-width: 1024px) {
    .header {
        justify-content: space-between;
        padding: 10px 30px 10px 30px;
    }

    .nav-bar {
        display: none;

    }

    .section-download-cv {
        display: none;
    }


    .menu-phone {
        display: block;
    }

    .nav-phone {
        display: flex;
        background-color: var(--accent);
        border: solid 1px;
        border-radius: 5px;
        border-color: var(--border);
        padding: 5px;
        cursor: pointer;
    }


    .nav-phone:hover {
        background-color: var(--hover);
    }


    .menu-desplegable {
        display: block;
        z-index: 10;
    }


    .menu-desplegable.desactivado {

        max-height: 0;
    }

    .menu-desplegable.activado {
        max-height: 100vh;

    }
}


@media (max-width: 768px) {}
</style>