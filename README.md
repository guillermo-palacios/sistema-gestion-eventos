# 🎟️ MDAS - Sistema de Gestión de Eventos y Entradas

Este proyecto es una aplicación de consola en **Java (Maven)** que simula un sistema completo de gestión y venta de entradas para eventos. Es una demostración de una **arquitectura de 3 capas (3-Tier Architecture)** y patrones de diseño de software empresarial.

## 🏛️ Arquitectura: 3 Capas (DAO/DTO/Managers)

El proyecto está diseñado con una estricta **Separación de Responsabilidades** para ser escalable y mantenible.

* **`dto` (Data Transfer Objects):**
    * Clases de datos puras (POJOs) como `Usuario.java`, `Evento.java`, etc.
    * Su único trabajo es almacenar y transferir datos.

* **`dao` (Data Access Objects):**
    * La única capa que "habla" con la base de datos.
    * Contiene toda la lógica **SQL** (cargada desde `sql.properties`) para realizar operaciones CRUD (Crear, Leer, Actualizar, Borrar).
    * Usa `DBConnection.java` para gestionar la conexión con **MariaDB**.

* **`mgr` (Managers - Capa de Negocio):**
    * El "cerebro" de la aplicación.
    * Coordina los DAO y DTO para ejecutar la lógica de negocio (ej: `TransaccionMgr` valida un monedero antes de llamar a `EntradaDAO`).

## ✨ Características Principales

* **Arquitectura de 3 Capas:** Implementación limpia de los patrones DAO, DTO y Manager.
* **Patrón de Diseño Factory:** Se utiliza `EntradaFactory.java` para crear dinámicamente diferentes tipos de entradas (`GENERAL`, `VIP`, `NUMERADA`).
* **Seguridad de Contraseñas:** Las contraseñas en la base de datos están hasheadas usando **bcrypt**.
* **Gestión de BBDD (DevOps):** Incluye scripts de shell (`.sh`) para instalar, exportar e importar la base de datos MariaDB, automatizando el ciclo de vida de la BBDD.
* **Configuración Externalizada:** Las consultas SQL y la configuración de la BBDD se cargan desde archivos `.properties`, evitando código "hardcodeado".

## 🛠️ Tecnologías Utilizadas

* **Java**
* **Maven** (Gestión de dependencias)
* **MariaDB** (Base de Datos Relacional)
* **JDBC** (Para la conexión a la BBDD)
* **Patrones de Diseño:** 3-Capas, DAO, DTO, Factory.
* **Shell Scripting (Bash)**

## 🏃 Cómo Ejecutar el Proyecto

1.  **Configurar la Base de Datos:**
    * Asegúrate de tener **MariaDB** instalado.
    * Ejecuta el script de instalación para configurar el usuario (`root`/`1234`) y crear la BBDD `mdas`:
        ```bash
        sudo ./instalar_bbdd.sh
        ```
    * Importa la estructura y los datos de ejemplo:
        ```bash
        ./importar_bbdd.sh
        ```

2.  **Compilar con Maven:**
    * Navega a la carpeta del proyecto Java: `cd mdas`
    * Compila y empaqueta el proyecto:
        ```bash
        mvn clean package
        ```

3.  **Ejecutar la Aplicación:**
    * Ejecuta el `.jar` que se ha creado en la carpeta `target/`:
        ```bash
        java -jar target/mdas-1.0-SNAPSHOT.jar 
        ```
