<script setup>
import { reactive, computed } from 'vue';
import Alerta from './Alerta.vue';

const alerta = reactive({
    tipo: '',
    mensaje: ''
});

const emit = defineEmits(['update:nombre', 'update:propietario', 'update:email', 'update:alta', 'update:sintomas',['guardar-paciente']]);

const props = defineProps({
    nombre: {
        type: String,
        required: true
    },
    propietario: {
        type: String,
        required: true
    },
    email: {
        type: String,
        required: true
    },
    alta: {
        type: String,
        required: true
    },
    sintomas: {
        type: String,
        required: true
    },
    id:{
        type:[String,null],
        required:true
    }
})

const validar = e => {
    if (Object.values(props).includes('')) {
        alerta.mensaje = 'Todos los campos son obligatorios';
        alerta.tipo = 'error';
        return;
    }

    emit('guardar-paciente');
    alerta.mensaje = 'Paciente Almacenado Correctamente';
    alerta.tipo = 'exito';

    setTimeout(()=>{
        Object.assign(alerta,{
            tipo:'',
            mensaje:''
        })
    },3000);
}

const editando = computed(()=>{
    return props.id;
});
</script>


<template>
    <section class="md:w-1/2">
        <h2 class="font-black text-3xl text-center">Seguimiento Pacientes</h2>
        <p class="text-lg mt-5 text-center mb-10">
            Añade Pacientes y <span class="text-indigo-600 font-bold">Administralos</span>
        </p>
        <Alerta v-if="alerta.mensaje" :alerta="alerta" />
        <form @submit.prevent="validar" action="" class="bg-white shadow-md rounded-lg py-10 px-5 mb-10">
            <div class="mb-5">
                <label for="mascota" class="block text-gray-700 uppercase font-bold">
                    Nombre Mascota
                </label>
                <input :value="nombre" @input="$emit('update:nombre', $event.target.value)"
                    class="border-2 focus:border-transparent w-full p-2 mt-2 placeholder-gray-400 rounded-md"
                    type="text" name="mascota" id="mascota" placeholder="Nombre de la mascota">
            </div>
            <div class="mb-5">
                <label for="propietario" class="block text-gray-700 uppercase font-bold">
                    Nombre Propietario
                </label>
                <input :value="propietario" @input="$emit('update:propietario', $event.target.value)"
                    class="border-2 focus:border-transparent w-full p-2 mt-2 placeholder-gray-400 rounded-md"
                    type="text" name="propietario" id="propietario" placeholder="Nombre del propietario">
            </div>
            <div class="mb-5">
                <label for="email" class="block text-gray-700 uppercase font-bold">
                    Correo
                </label>
                <input :value="email" @input="$emit('update:email', $event.target.value)"
                    class="border-2 focus:border-transparent w-full p-2 mt-2 placeholder-gray-400 rounded-md"
                    type="email" name="email" id="email" placeholder="correo">
            </div>

            <div class="mb-5">
                <label for="alta" class="block text-gray-700 uppercase font-bold">
                    Alta
                </label>
                <input :value="alta" @input="$emit('update:alta', $event.target.value)"
                    class="border-2 focus:border-transparent w-full p-2 mt-2 placeholder-gray-400 rounded-md"
                    type="date" name="alta" id="alta">
            </div>
            <div class="mb-5">
                <label for="sintomas" class="block text-gray-700 uppercase font-bold">
                    Síntomas
                </label>
                <textarea :value="sintomas" @input="$emit('update:sintomas', $event.target.value)"
                    class="border-2 focus:border-transparent w-full p-2 mt-2 placeholder-gray-400 rounded-md h-40"
                    name="sintomas" id="sintomas" placeholder="Describe los síntomas"></textarea>
            </div>

            <input type="submit" :value="[editando ? 'Guardar Cambios': 'Registrar Paciente']"
                class="bg-indigo-600 w-full p-3 text-white uppercase font-bold hover:bg-indigo-700 cursor-pointer transition-colors rounded-lg">
        </form>
    </section>
</template>
