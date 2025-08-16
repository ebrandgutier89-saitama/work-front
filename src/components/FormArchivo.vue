<template>
 <div id="app">
    <div class="form-container">
    <div><p>Datos en index db -> {{ archivos.length }}</p></div>    
    <form @submit.prevent="guardarArchivos">
      <label>Nombre:</label>
      <input type="text" v-model="nombre" required><br><br>
      <label>Imagen:</label>
      <input type="file" @change="seleccionarImagen" accept="image/*" required><br><br>
      <button type="submit">Guardar en index db</button>
    </form>
</div>
<div class="table-container">
    <table v-if="archivos.length > 0">
      <thead>
        <tr>
          <th>ID</th>
          <th>Nombre</th>
          <th>Imagen</th>
          <th>Acciones</th>
        </tr>
      </thead>
      <tbody>
        <tr v-for="archivo in archivos" :key="archivo.id">
          <td>{{ archivo.id }}</td>
          <td>{{ archivo.nombre }}</td>
          <td>{{ archivo.file.substring(24, 44) }}</td>
          <td><button @click="eliminarArchivo(archivo.id)">Eliminar</button></td>
        </tr>
      </tbody>
    </table>
    <p v-else>No hay datos guardados.</p>
</div>
  </div>
</template>

<script>
import Dexie from 'dexie';

export default {
  name: 'App',
  data() {
    return {
      nombre: '',
      file: '',
      archivos: []
    };
  },
  mounted() {
    this.cargarArchivos();
  },
  methods: {
    seleccionarImagen(event) {
      const file = event.target.files[0];
      if (file) {
        const reader = new FileReader();
        reader.onload = (e) => {
          this.file = e.target.result;
        };
        reader.readAsDataURL(file);
      }
    },
    guardarArchivos() {
      db.archivos.add({
        nombre: this.nombre,
        file: this.file
      }).then(() => {
        this.nombre = '';
        this.file = '';
        this.cargarArchivos();
      });
    },
    cargarArchivos() {
      db.archivos.toArray().then(archivos => {
        this.archivos = archivos;
      });
    },
    eliminarArchivo(id) {
      db.archivos.delete(id).then(() => {
        this.cargarArchivos();
      });
    }
  }
};

// Configuración de Dexie.js
const db = new Dexie('DBArchivos');
db.version(1).stores({
  archivos: '++id, nombre, file'
});
</script>

<style>
#app {
  font-family: 'Avenir', Helvetica, Arial, sans-serif;
  -webkit-font-smoothing: antialiased;
  -moz-osx-font-smoothing: grayscale;
  text-align: center;
  color: #2c3e50;
  margin-top: 60px;
}
</style>