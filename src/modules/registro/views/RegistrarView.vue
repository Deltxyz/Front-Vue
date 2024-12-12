<template>
    <div>
        <h2>Formulario de Registro</h2>

        <Form :validation-schema="schema" @submit="onSubmit">
            <div class="form">
                <label for="nombre">Nombre</label>
                <Field v-model="nombre" type="text" id="nombre" name="nombre" placeholder="Ingrese su nombre"/>
                <ErrorMessage name="nombre"></ErrorMessage>
            </div>

            <div class="form">
                <label for="email">Correo</label>
                <Field v-model="email" type="email"id="email" name="email" placeholder="Ingrese su email"/>
                <ErrorMessage name="email"></ErrorMessage>
            </div>

            <div class="form">
                <button type="submit">Registrar</button>
            </div>

        </form>

    </div>

</template>


<script setup>
import { Form, Field, ErrorMessage} from 'vee-validate';
import { schema } from '../schemas/validationSchema';
import { useRegistrarStore } from '../stores/registrarStore'
import { ref } from 'vue';

const registrarStore = useRegistrarStore();
const nombre = ref('');
const email = ref('');

const onSubmit = (values) => {
    registrarStore.guardarRegistro(nombre.value, email.value);

  alert('Formulario enviado correctamente: ' + JSON.stringify(values));
};

</script>


<style scoped>
.form {
    margin-bottom: 10px;
}

</style>