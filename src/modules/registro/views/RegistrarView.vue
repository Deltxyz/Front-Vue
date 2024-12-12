<template>
    <div>
        <h2>Formulario de Registro</h2>

        <Form :validation-schema="schema" @submit="onSubmit">
            <div class="form">
                <label for="nombre">Nombre</label>
                <Field type="text" id="nombre" name="nombre" placeholder="Ingrese su nombre"/>
                <ErrorMessage name="nombre"></ErrorMessage>
            </div>

            <div class="form">
                <label for="email">Correo</label>
                <Field type="email"id="email" name="email" placeholder="Ingrese su email"/>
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

const onSubmit = (values) => {
  alert('Formulario enviado correctamente: ' + JSON.stringify(values));
};

</script>


<style scoped>
.form {
    margin-bottom: 10px;
}

</style>