<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Gran Victoria del E.F. BASE MONTMELL</title>
    <style>
        /* Estilos CSS */
        body {
            font-family: 'Arial', sans-serif;
            margin: 0;
            padding: 0;
            background-color: #f0f0f0;
            color: #333;
        }

        .container {
            width: 90%;
            max-width: 1200px;
            margin: 0 auto;
            padding: 20px 0;
        }

        /* Encabezado */
        header {
            background-color: #ff8c00; 
            color: white;
            padding: 20px 0;
            text-align: center;
            box-shadow: 0 4px 8px rgba(0, 0, 0, 0.2);
        }

        header h1 {
            margin: 0;
            font-size: 2.5em;
            letter-spacing: 2px;
        }
        
        /* Logo */
        .logo-box {
            text-align: center;
            margin-bottom: 10px;
        }
        .logo-box img {
            max-width: 150px;
            height: auto;
            border-radius: 5px;
            border: 4px solid white;
        }

        /* Contenido */
        .content-section {
            background-color: white;
            padding: 30px;
            margin: 25px 0;
            border-radius: 10px;
            box-shadow: 0 4px 6px rgba(0, 0, 0, 0.1);
            line-height: 1.7;
        }

        .content-section h2 {
            color: #1a1a1a;
            border-bottom: 3px solid #ff8c00;
            padding-bottom: 10px;
            margin-bottom: 20px;
            font-size: 1.8em;
        }

        /* Listas */
        .list-style {
            list-style-type: none;
            padding-left: 0;
        }
        .list-style li {
            margin-bottom: 10px;
            font-size: 1.1em;
            padding-left: 10px;
        }
        .list-style.goleadores li::before {
            content: "⚡ "; 
            color: #ff8c00;
            font-weight: bold;
        }
        .list-style.cuerpo-tecnico li::before {
            content: "➡️ "; 
            color: #000080; 
            font-weight: bold;
        }

        /* Media Gallery (Organización 2x2) */
        .media-gallery {
            display: grid;
            /* Dos columnas de igual ancho para pantallas medianas y grandes */
            grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
            gap: 20px;
            margin-top: 30px;
        }

        .media-item {
            text-align: center;
            overflow: hidden; 
            border-radius: 8px;
            background-color: #fff;
            box-shadow: 0 2px 5px rgba(0, 0, 0, 0.1);
        }

        .media-item img,
        .media-item video {
            width: 100%;
            height: 250px; /* Altura fija para uniformidad visual */
            object-fit: cover; 
            display: block;
        }
        
        /* Mensaje final */
        .mensaje-final {
            text-align: center;
            font-size: 1.5em;
            font-weight: bold;
            color: #ff8c00;
            margin-top: 30px;
            padding: 15px;
            border: 2px dashed #ff8c00;
            border-radius: 8px;
        }

        /* Pie de página */
        footer {
            text-align: center;
            padding: 20px;
            margin-top: 40px;
            background-color: #1a1a1a;
            color: white;
            border-radius: 0 0 10px 10px;
        }

        @media (max-width: 600px) {
            .media-gallery {
                grid-template-columns: 1fr; /* Una sola columna en móviles */
            }
        }
    </style>
</head>
<body>

    <header>
        <div class="container">
            <div class="logo-box">
                <img src="c1118388-056c-4667-b4b4-0b4ba3fb2837.JPG" alt="Logo E.F. BASE MONTMELL">
            </div>
            <h1>🧡⚽ GRAN VICTORIA DEL E.F. BASE MONTMELL 💪🔥</h1>
        </div>
    </header>

    <div class="container">
        <section class="content-section">
            <h2>Crónica del Partido</h2>
            <p>El pasado **Viernes 3 de Octubre** nuestro equipo cadete del **E.F. BASE MONTMELL** se enfrentó al **Bellvei** en un partido lleno de intensidad, compañerismo y buen fútbol.</p>
            <p>El resultado final fue un **1-3 a favor de los nuestros**, demostrando una vez más el esfuerzo y la unión de todo el grupo.</p>

            <h3>⚽ Goleadores del encuentro:</h3>
            <ul class="list-style goleadores">
                <li>**Adam Ouraichi**, autor de un doblete de **tiro libre espectacular** que marcó la diferencia.</li>
                <li>**Aaron Ropero**, cerrando el marcador con un gran tanto que selló la victoria.</li>
            </ul>

            <h3>👏 El trabajo increíble de todo el equipo:</h3>
            <p><strong>Izan Juárez, Kilyan Miquel, Yael Miquel, Ismael Asbai, Fran Blanco, Elian Mata, Aaron Morgado, Yunai Ajenjo y Juan Antonio</strong> lucharon cada balón con garra y corazón.</p>
        </section>
        
        <section class="content-section">
            <h2>🎥 Galería de la Jornada 📸</h2>
            <div class="media-gallery">
                
                <div class="media-item">
                    <img src="media/68d6d942-7cdb-44b6-aa62-f2b0fe4e3396.jpg" alt="Equipo Cadete en el vestuario">
                </div>

                <div class="media-item">
                    <video controls src="media/Grabación 2025-10-07 160205.mp4" poster="media/IMG_3733.jpg">
                        Tu navegador no soporta el elemento de video.
                    </video>
                </div>

                <div class="media-item">
                    <video controls src="media/Grabación 2025-10-07 154518.mp4">
                        Tu navegador no soporta el elemento de video.
                    </video>
                </div>
                
                <div class="media-item">
                    <video controls src="media/Grabación 2025-10-07 154648.mp4">
                        Tu navegador no soporta el elemento de video.
                    </video>
                </div>
            </div>
        </section>

        <section class="content-section">
            <h2>La Familia Estructural 💼</h2>
            <ul class="list-style cuerpo-tecnico">
                <li>**Presidente:** Eduardo</li>
                <li>**Entrenadores:** Cristóbal y Javi</li>
                <li>**Delegados:** Ezequiel y Eduardo</li>
                <li>**Educador:** Aaron</li>
            </ul>
            <p>💪 Este triunfo no solo refleja el resultado en el marcador, sino el esfuerzo de toda una familia que crece día a día en La Juncosa del Montmell, representando con orgullo al **Baix Penedès**.</p>

            <div class="mensaje-final">
                🟠 ¡Vamos Montmell! Orgullosos de este gran equipo. 🧡
            </div>
        </section>
    </div>

    <footer>
        &copy; 2025 E.F. BASE MONTMELL. Orgullosos del Baix Penedès.
    </footer>

</body>
</html>
