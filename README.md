# 📚 API de Gestión de Libros

## 🧾 Descripción

Este proyecto consiste en el desarrollo de una API REST para la gestión de libros utilizando Spring Boot. Permite realizar operaciones CRUD sobre una base de datos en memoria H2.

---

## ⚙️ Tecnologías utilizadas

* Java
* Spring Boot
* Spring Data JPA
* H2 Database
* IntelliJ IDEA

---

## 🚀 Ejecución del proyecto

1. Abrir el proyecto en IntelliJ IDEA
2. Ejecutar la clase principal
3. Acceder a:
   http://localhost:8080/api/libros

---

## 📡 Endpoints principales

| Método | Endpoint                   | Descripción    |
| ------ | -------------------------- | -------------- |
| GET    | /api/libros                | Listar libros  |
| POST   | /api/libros                | Crear libro    |
| DELETE | /api/libros/{id}           | Eliminar libro |
| GET    | /api/libros/buscar?q=texto | Buscar libro   |

---

## 🧪 Evidencias

### ✔ 1. Creación de libro (POST)

📸 Evidencia:
![Captura POST](img/CAP1.png)

---

### ✔ 2. Listado de libros (GET)

📸 Evidencia:
![Captura POST](img/CAP2.png)


---

### ✔ 3. Eliminación de libro (DELETE)

  ![Captura POST](img/DELETE.png)

---

### ✔ 4. Base de datos H2

La consola H2 permite visualizar la tabla **LIBROS** con los registros creados.

📍 URL: http://localhost:8080/h2-console

📸 Evidencia:
![Captura POST](img/H2.png)

---

