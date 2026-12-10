Profesores: York
Descripción del Proyecto
En esta actividad hicimos un minijuego de piedra papel o tijera

Integrantes 
Apellido, Nombre -León Melgarejo
Requisitos e Instalación
Tener instalado C++ y Git.
Clonar el repositorio:
git clone https://github.com/letan-doto07/piedrapapelotijera
Instalar Flask desde la terminal de VSCode:
pip install flask

Ejecución

Para encender el servidor, situarse en la carpeta src del proyecto  y ejecutar main.cpp

/piedrapapelotijera/
├── .gitattributes                  <-- Normalización de finales de línea
├── .gitignore                      <-- Exclusiones (.exe, *.out, .vscode/)
├── LICENSE                         <-- Licencia MIT escolar
├── README.md                       <-- Portada del proyecto con integrantes
├── docs/                           <-- Entregables y documentación
│   ├── InformeEEST1_LPR2026_ACT07_G03_CarlMenger_Informe_v1.0.0.pdf <-- Informe APA v7
│   └── manuales                
│   	├── manual_programador_v1.0.0.pdf
│   	├── manual_programador_v1.0.0.md
│   	├── manual_usuario_v1.0.0.pdf
│   	├── manual_usuario_v1.0.0.md
├── CHANGELOG.md                <-- Historial de versiones del software
├── src/                            <-- Código fuente compilable
│   ├── main.cpp                    <-- Programa principal del juego en C++
├── data/                            <-- Para archivos persistentes
│   └── historial_partidas.txt     <-- Archivo de persistencia generado
└── capturas/                       <-- Evidencias de ejecución (.png)
    ├── jugada_consola.png          <-- Captura del menú y partida jugada
    └── archivo_disco.png           <-- Captura del archivo .txt abierto
