# Calendario-de-adviento
<!DOCTYPE html>
<html lang="es">
<head>
	<meta charset="UTF-8">
	<title>Calendario de Adviento</title>
	<style>
		body {
			font-family: system-ui, -apple-system, BlinkMacSystemFont, "Segoe UI", sans-serif;
			background: #000; /* para que se vea bien el borde del calendario */
			margin: 0;
			padding: 0;
			display: flex;
			justify-content: center;
			align-items: center;
			min-height: 100vh;
		}

		.calendario-wrapper {
			position: relative;
			max-width: 900px;   /* ajusta al tamaño que quieras */
			width: 100%;
		}

		.calendario-img {
			width: 100%;
			height: auto;
			display: block;
		}

		/* Capa de botones encima de la imagen */
		.zona-click {
			position: absolute;
			top: 0;
			left: 0;
			width: 100%;
			height: 100%;
			pointer-events: none; /* solo los botones internos reciben clics */
		}

		.dia {
			position: absolute;
			width: 10%;    /* tamaño aproximado, ajusta a tu diseño */
			height: 8%;    /* tamaño aproximado, ajusta a tu diseño */
			border-radius: 8px;
			pointer-events: auto;
			cursor: pointer;
			/* Color de depuración: coméntalo cuando ya estén bien puestos */
			/* background: rgba(255,0,0,0.25); */
		}

		.dia.desbloqueado {
			/* para depurar se puede ver el área; luego puedes quitar el fondo */
			background: rgba(0, 255, 0, 0.15);
		}

		.dia.bloqueado {
			cursor: not-allowed;
			background: rgba(0, 0, 0, 0.35);
		}
	</style>
</head>
<body>
	<div class="calendario-wrapper">
		<!-- Aquí usas TU imagen de calendario completa (título, 4x6, pestaña, 4x6) -->
		<img class="calendario-img" src="calendario-completo.png" alt="Calendario de Adviento">

		<!-- Zona donde ponemos los 24 botones transparentes -->
		<div class="zona-click" id="zonaClick"></div>
	</div>

	<script>
		// CONFIGURACIÓN DE FECHA
		const year = 2025;
		const month = 11;  // diciembre = 11
		const firstDay = 1;
		const lastDay = 24;
		const soloDiaActual = true;  // solo el día actual desbloqueado

		const hoy = new Date();
		const hoyDia = hoy.getDate();
		const hoyMes = hoy.getMonth();
		const hoyAnio = hoy.getFullYear();

		const zonaClick = document.getElementById('zonaClick');

		/**
		 * AQUÍ DEFINES LAS POSICIONES DE CADA DÍA
		 * Valores en PORCENTAJE relativos al tamaño de la imagen.
		 * top: distancia desde arriba
		 * left: distancia desde la izquierda
		 *
		 * EJEMPLO:
		 * - Primer bloque 4x6 arriba (días 1–12)
		 * - Pestaña en medio (sin clic)
		 * - Segundo bloque 4x6 abajo (días 13–24)
		 */
		const posiciones = {
			1:  { top: 20, left:  5 },
			2:  { top: 20, left: 20 },
			3:  { top: 20, left: 35 },
			4:  { top: 20, left: 50 },
			5:  { top: 20, left: 65 },
			6:  { top: 20, left: 80 },

			7:  { top: 32, left:  5 },
			8:  { top: 32, left: 20 },
			9:  { top: 32, left: 35 },
			10: { top: 32, left: 50 },
			11: { top: 32, left: 65 },
			12: { top: 32, left: 80 },

			/* pestaña en medio: NO hace falta botón aquí si ya va el enlace en Stories */

			13: { top: 60, left:  5 },
			14: { top: 60, left: 20 },
			15: { top: 60, left: 35 },
			16: { top: 60, left: 50 },
			17: { top: 60, left: 65 },
			18: { top: 60, left: 80 },

			19: { top: 72, left:  5 },
			20: { top: 72, left: 20 },
			21: { top: 72, left: 35 },
			22: { top: 72, left: 50 },
			23: { top: 72, left: 65 },
			24: { top: 72, left: 80 },
		};

		function crearBotonDia(dia) {
			const conf = posiciones[dia];
			if (!conf) return; // por si falta alguno

			const boton = document.createElement('div');
			boton.classList.add('dia');
			boton.style.top = conf.top + '%';
			boton.style.left = conf.left + '%';

			let desbloqueado = false;

			if (hoyAnio > year || (hoyAnio === year && hoyMes > month)) {
				desbloqueado = true;
			} else if (hoyAnio === year && hoyMes === month) {
				if (soloDiaActual) {
					debloqueado = (dia === hoyDia);
				} else {
					debloqueado = (dia <= hoyDia);
				}
			} else {
				debloqueado = false;
			}

			if (desbloqueado) {
				boton.classList.add('desbloqueado');
				boton.addEventListener('click', () => {
					window.location.href = `dia${dia}.html`;
				});
			} else {
				boton.classList.add('bloqueado');
			}

			zonaClick.appendChild(boton);
		}

		for (let dia = firstDay; dia <= lastDay; dia++) {
			crearBotonDia(dia);
		}
	</script>
</body>
</html>
