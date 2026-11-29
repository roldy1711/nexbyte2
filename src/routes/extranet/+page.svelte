
<script>
	import { onMount } from 'svelte';
	import { goto } from '$app/navigation';
	import { supabase } from '#lib/supabase';

	// ==========================================
	// ESTADOS
	// ==========================================

	let email = $state('');
	let password = $state('');

	let user = $state(null);
	let perfil = $state(null);
	let productos = $state([]);
	let catalogoProductos = $state([]);
	let productoSugerenciaId = $state('');
	let textoSugerencia = $state('');
	let enviandoSugerencia = $state(false);

	let cargando = $state(true);
	let ingresando = $state(false);
	let actualizando = $state(false);
	let guardando = $state('');

	let error = $state('');
	let mensaje = $state('');

	let stockEditado = $state({});
	let busqueda = $state('');
	let filtro = $state('todos');
	let orden = $state('nombre');
	let mostrarDetalles = $state('');


	let imagenesConError = $state({});

	// Fotografías reales de referencia por tipo de producto.
	const IMAGENES_REALES_POR_CATEGORIA = [
		{
			palabrasClave: ['procesador', 'cpu', 'intel', 'amd', 'ryzen', 'core'],
			principal: 'https://commons.wikimedia.org/wiki/Special:FilePath/Intel_CPU_Core_i7_2600K_Sandy_Bridge_top.jpg?width=640',
			secundaria: 'https://commons.wikimedia.org/wiki/Special:FilePath/Cpu.jpg?width=640',
			etiqueta: 'PROCESADORES'
		},
		{
			palabrasClave: ['gráfica', 'grafica', 'gpu', 'video', 'nvidia', 'geforce', 'radeon', 'rtx', 'gtx'],
			principal: 'https://commons.wikimedia.org/wiki/Special:FilePath/NVIDIA_GPU.jpg?width=640',
			secundaria: 'https://commons.wikimedia.org/wiki/Special:FilePath/Inside_a_desktop_computer_with_MSI_graphics_card.jpg?width=640',
			etiqueta: 'TARJETAS GRÁFICAS'
		},
		{
			palabrasClave: ['ram', 'memoria', 'ddr4', 'ddr5', 'sodimm'],
			principal: 'https://commons.wikimedia.org/wiki/Special:FilePath/RAM_Module_(SDRAM-DDR4).jpg?width=640',
			secundaria: 'https://commons.wikimedia.org/wiki/Special:FilePath/DDR4_Ram_IMGP5859_smial_wp.jpg?width=640',
			etiqueta: 'MEMORIAS RAM'
		},
		{
			palabrasClave: ['almacenamiento', 'ssd', 'nvme', 'disco', 'hdd', 'm.2', 'unidad'],
			principal: 'https://commons.wikimedia.org/wiki/Special:FilePath/NVMe_SSd.jpg?width=640',
			secundaria: 'https://commons.wikimedia.org/wiki/Special:FilePath/A_2230_NVME_SSD.jpg?width=640',
			etiqueta: 'ALMACENAMIENTO'
		},
		{
			palabrasClave: ['periférico', 'periferico', 'teclado', 'mouse', 'ratón', 'raton', 'auricular', 'headset', 'accesorio'],
			principal: 'https://commons.wikimedia.org/wiki/Special:FilePath/GamingKeyboard.jpg?width=640',
			secundaria: 'https://commons.wikimedia.org/wiki/Special:FilePath/CM_Storm_Inferno_Gaming_Mouse.jpg?width=640',
			etiqueta: 'PERIFÉRICOS'
		},
		{
			palabrasClave: ['monitor', 'pantalla', 'display'],
			principal: 'https://commons.wikimedia.org/wiki/Special:FilePath/Monitor_PC.jpg?width=640',
			secundaria: 'https://commons.wikimedia.org/wiki/Special:FilePath/Monitor_ultrawide_21_9.jpg?width=640',
			etiqueta: 'MONITORES'
		},
		{
			palabrasClave: ['red', 'redes', 'router', 'switch', 'wifi', 'wi-fi', 'ethernet', 'conectividad'],
			principal: 'https://commons.wikimedia.org/wiki/Special:FilePath/20150208ipTIME_A2004NS_Wireless_router.jpg?width=640',
			secundaria: 'https://commons.wikimedia.org/wiki/Special:FilePath/ZyXEL_desktop_Ethernet_switch.jpg?width=640',
			etiqueta: 'REDES'
		},
		{
			palabrasClave: ['computadora', 'pc', 'laptop', 'portátil', 'portatil', 'equipo', 'workstation', 'escritorio', 'gabinete'],
			principal: 'https://commons.wikimedia.org/wiki/Special:FilePath/Informatique_gaming_pc.jpg?width=640',
			secundaria: 'https://commons.wikimedia.org/wiki/Special:FilePath/Lenovo_ThinkPad_T490.jpg?width=640',
			etiqueta: 'COMPUTADORAS'
		}
	];

	const RESPALDO_GENERAL = {
		principal: 'https://commons.wikimedia.org/wiki/Special:FilePath/Desktop_Computer_Motherboard.jpg?width=640',
		secundaria: 'https://commons.wikimedia.org/wiki/Special:FilePath/Laptop_picture.jpg?width=640',
		etiqueta: 'HARDWARE & TECH'
	};

	function obtenerConfigImagen(producto) {
		const texto = `${producto?.name || ''} ${producto?.description || ''}`.toLowerCase();
		return IMAGENES_REALES_POR_CATEGORIA.find((item) =>
			item.palabrasClave.some((palabra) => texto.includes(palabra))
		) || RESPALDO_GENERAL;
	}

	function obtenerUrlImagenActual(producto) {
		const id = String(producto?.id ?? '');
		const nivel = imagenesConError[id] ?? 0;
		const config = obtenerConfigImagen(producto);
		const urlSupabase = typeof producto?.image_url === 'string'
			? producto.image_url.trim()
			: '';

		if (nivel === 0) return urlSupabase || config.principal;
		if (nivel === 1) return urlSupabase ? config.principal : config.secundaria;
		if (nivel === 2 && urlSupabase) return config.secundaria;
		return null;
	}

	function manejarErrorImagen(producto) {
		const id = String(producto?.id ?? '');
		const actual = imagenesConError[id] ?? 0;
		const tieneUrlSupabase = Boolean(
			typeof producto?.image_url === 'string' && producto.image_url.trim()
		);
		const maxNivel = tieneUrlSupabase ? 3 : 2;

		if (actual < maxNivel) {
			imagenesConError = { ...imagenesConError, [id]: actual + 1 };
		}
	}

	function obtenerEtiquetaImagen(producto) {
		return obtenerConfigImagen(producto).etiqueta;
	}

	let canalProductos = null;
  // ==========================================
// ASIGNACIÓN AUTOMÁTICA DE PRODUCTOS
// ==========================================

async function asignarProductosAutomaticamente() {
	try {
		const { data, error: asignacionError } = await supabase.rpc(
			'asignar_productos_proveedor'
		);

		if (asignacionError) throw asignacionError;

		const cantidad = Number(data || 0);

		if (cantidad > 0) {
			mensaje = `Se te asignaron ${cantidad} producto(s) nuevo(s) a tu inventario.`;
		}

		return cantidad;
	} catch (e) {
		console.error('Error al asignar productos:', e);

		error = 'No se pudieron asignar productos automáticamente. Comprueba que hayas creado la función SQL en Supabase.';

		return 0;
	}
}

	// ==========================================
	// INICIO Y COMPROBACIÓN DE SESIÓN
	// ==========================================

	onMount(() => {
		let activo = true;

		async function iniciar() {
			try {
				const { data, error: sessionError } =
					await supabase.auth.getSession();

				if (sessionError) throw sessionError;

				if (data.session?.user && activo) {
					await verificarProveedor(data.session.user);
				}
			} catch (e) {
				error = e.message || 'No se pudo comprobar la sesión.';
			} finally {
				if (activo) cargando = false;
			}
		}

		iniciar();

		return () => {
			activo = false;
			if (canalProductos) {
				supabase.removeChannel(canalProductos);
			}
		};
	});

	async function verificarProveedor(usuario) {
	error = '';
	mensaje = '';

	const { data: datosPerfil, error: errorPerfil } =
		await supabase
			.from('profiles')
			.select('id, full_name, role')
			.eq('id', usuario.id)
			.maybeSingle();

	if (errorPerfil) {
		error = 'No se pudo comprobar tu perfil. Revisa los permisos de Supabase.';
		return false;
	}

	// No cerramos la sesión si el usuario tiene otro rol.
	if (!datosPerfil || datosPerfil.role !== 'proveedor') {
		user = usuario;
		perfil = datosPerfil || null;
		productos = [];
		return false;
	}

	user = usuario;
	perfil = datosPerfil;

	// Primero asignamos los productos que le falten.
	await asignarProductosAutomaticamente();

	// Después cargamos su inventario.
	await cargarProductos();
	await cargarCatalogoProductos();
	activarActualizacionTiempoReal();

	return true;
}


	// ==========================================
	// INICIAR SESIÓN
	// ==========================================

	async function iniciarSesion() {
		error = '';
		mensaje = '';

		if (!email.trim() || !password) {
			error = 'Completa el correo y la contraseña.';
			return;
		}

		ingresando = true;

		try {
			const { data, error: loginError } =
				await supabase.auth.signInWithPassword({
					email: email.trim(),
					password
				});

			if (loginError) throw loginError;

			if (!data.user) {
				throw new Error('No se pudo identificar la cuenta.');
			}

			const autorizado = await verificarProveedor(data.user);

			if (!autorizado && !error) {
				error = 'Esta cuenta no tiene permisos de proveedor. Tu sesión permanece abierta.';
			}

			password = '';
		} catch (e) {
			error = e.message || 'No se pudo iniciar sesión.';
		} finally {
			ingresando = false;
		}
	}

	// ==========================================
	// CARGAR INVENTARIO
	// ==========================================

	async function cargarProductos() {
		if (!user || perfil?.role !== 'proveedor') return;

		actualizando = true;
		error = '';

		try {
			const { data, error: consultaError } = await supabase
				.from('products')
				.select(`
					id,
					name,
					description,
					price,
					stock,
					image_url,
					is_active,
					created_at
				`)
				.eq('supplier_id', user.id)
				.order('created_at', { ascending: false });

			if (consultaError) throw consultaError;

			productos = data || [];

			const valores = {};

			for (const producto of productos) {
				valores[producto.id] = String(producto.stock ?? 0);
			}

			stockEditado = valores;
		} catch (e) {
			error = e.message || 'No se pudo cargar el inventario.';
		} finally {
			actualizando = false;
		}
	}

	// ==========================================
	// CATÁLOGO GENERAL DE PRODUCTOS DISPONIBLES
	// ==========================================

	async function cargarCatalogoProductos() {
		if (!user || perfil?.role !== 'proveedor') return;

		try {
			const { data, error: catalogoError } = await supabase
				.from('products')
				.select('id, name, description, price, stock, image_url, is_active')
				.eq('is_active', true)
				.order('name', { ascending: true });

			if (catalogoError) throw catalogoError;
			catalogoProductos = data || [];
		} catch (e) {
			console.error('No se pudo cargar el catálogo:', e);
			error = 'No se pudo cargar el catálogo general. Revisa los permisos de lectura de products en Supabase.';
		}
	}

	async function enviarSugerencia(producto) {
		const mensajeSugerencia = textoSugerencia.trim();

		if (!mensajeSugerencia) {
			error = 'Escribe tu sugerencia antes de enviarla.';
			return;
		}

		if (mensajeSugerencia.length > 1000) {
			error = 'La sugerencia no puede superar los 1000 caracteres.';
			return;
		}

		enviandoSugerencia = true;
		error = '';
		mensaje = '';

		try {
			const { error: sugerenciaError } = await supabase
				.from('product_suggestions')
				.insert({
					supplier_id: user.id,
					product_id: producto.id,
					message: mensajeSugerencia
				});

			if (sugerenciaError) throw sugerenciaError;

			mensaje = `Tu sugerencia sobre "${producto.name}" fue enviada al administrador.`;
			productoSugerenciaId = '';
			textoSugerencia = '';
		} catch (e) {
			console.error(e);
			error = 'No se pudo enviar la sugerencia. Comprueba que creaste la tabla product_suggestions y sus políticas en Supabase.';
		} finally {
			enviandoSugerencia = false;
		}
	}

	// ==========================================
	// ACTUALIZACIÓN EN TIEMPO REAL
	// ==========================================

	function activarActualizacionTiempoReal() {
		if (!user) return;

		if (canalProductos) {
			supabase.removeChannel(canalProductos);
		}

		canalProductos = supabase
			.channel('inventario-proveedor-' + user.id)
			.on(
				'postgres_changes',
				{
					event: '*',
					schema: 'public',
					table: 'products',
					filter: 'supplier_id=eq.' + user.id
				},
				() => {
					cargarProductos();
					cargarCatalogoProductos();
				}
			)
			.subscribe();
	}

	// ==========================================
	// CAMBIAR STOCK
	// ==========================================

	function cambiarStock(id, valor) {
		stockEditado = {
			...stockEditado,
			[id]: valor
		};

		mensaje = '';
		error = '';
	}

	function stockValido(valor) {
		const cantidad = Number(valor);

		return (
			String(valor).trim() !== '' &&
			Number.isInteger(cantidad) &&
			cantidad >= 0
		);
	}

	function tieneCambios(producto) {
		return String(stockEditado[producto.id]) !==
			String(producto.stock ?? 0);
	}

	async function actualizarStock(producto) {
		const valor = stockEditado[producto.id];

		if (!stockValido(valor)) {
			error = `La cantidad de "${producto.name}" debe ser un número entero igual o mayor que cero.`;
			return false;
		}

		guardando = producto.id;
		error = '';
		mensaje = '';

		try {
			const { data, error: updateError } = await supabase
				.from('products')
				.update({ stock: Number(valor) })
				.eq('id', producto.id)
				.eq('supplier_id', user.id)
				.select('id, stock')
				.maybeSingle();

			if (updateError) throw updateError;

			if (!data) {
				throw new Error('No se actualizó el producto. Comprueba que siga asignado a tu cuenta.');
			}

			productos = productos.map((p) =>
				p.id === producto.id
					? { ...p, stock: data.stock }
					: p
			);

			stockEditado = {
				...stockEditado,
				[producto.id]: String(data.stock)
			};

			mensaje = `Existencias de "${producto.name}" actualizadas correctamente.`;
			return true;
		} catch (e) {
			error = e.message || 'No se pudo actualizar el stock.';
			return false;
		} finally {
			guardando = '';
		}
	}

	// ==========================================
	// GUARDAR TODOS LOS CAMBIOS
	// ==========================================

	async function guardarTodos() {
		const pendientes = productos.filter((p) => tieneCambios(p));

		if (pendientes.length === 0) {
			mensaje = 'No tienes cambios pendientes.';
			return;
		}

		const invalidos = pendientes.filter(
			(p) => !stockValido(stockEditado[p.id])
		);

		if (invalidos.length > 0) {
			error = 'Hay cantidades inválidas. Corrige los campos marcados antes de guardar.';
			return;
		}

		actualizando = true;
		error = '';
		mensaje = '';

		let exitosos = 0;
		const fallidos = [];

		for (const producto of pendientes) {
			try {
				const { data, error: updateError } = await supabase
					.from('products')
					.update({ stock: Number(stockEditado[producto.id]) })
					.eq('id', producto.id)
					.eq('supplier_id', user.id)
					.select('id, stock')
					.maybeSingle();

				if (updateError) throw updateError;
				if (!data) throw new Error('No se pudo confirmar la actualización.');

				productos = productos.map((p) =>
					p.id === producto.id
						? { ...p, stock: data.stock }
						: p
				);

				stockEditado = {
					...stockEditado,
					[producto.id]: String(data.stock)
				};

				exitosos++;
			} catch (e) {
				fallidos.push(producto.name);
			}
		}

		actualizando = false;

		if (fallidos.length === 0) {
			mensaje = `Se actualizaron correctamente ${exitosos} productos.`;
		} else {
			error = `Se actualizaron ${exitosos} productos. No se pudieron actualizar: ${fallidos.join(', ')}.`;
		}
	}

	// ==========================================
	// BÚSQUEDA, FILTROS Y ORDEN
	// ==========================================

	let productosFiltrados = $derived.by(() => {
		let resultado = [...productos];

		const texto = busqueda.trim().toLowerCase();

		if (texto) {
			resultado = resultado.filter((p) =>
				(p.name || '').toLowerCase().includes(texto) ||
				(p.description || '').toLowerCase().includes(texto)
			);
		}

		if (filtro === 'disponibles') {
			resultado = resultado.filter(
				(p) => p.is_active && Number(stockEditado[p.id]) > 5
			);
		}

		if (filtro === 'stock_bajo') {
			resultado = resultado.filter(
				(p) => p.is_active &&
					Number(stockEditado[p.id]) > 0 &&
					Number(stockEditado[p.id]) <= 5
			);
		}

		if (filtro === 'agotados') {
			resultado = resultado.filter(
				(p) => Number(stockEditado[p.id]) === 0
			);
		}

		if (filtro === 'inactivos') {
			resultado = resultado.filter((p) => !p.is_active);
		}

		if (orden === 'nombre') {
			resultado.sort((a, b) =>
				(a.name || '').localeCompare(b.name || '')
			);
		}

		if (orden === 'precio_mayor') {
			resultado.sort(
				(a, b) => Number(b.price || 0) - Number(a.price || 0)
			);
		}

		if (orden === 'precio_menor') {
			resultado.sort(
				(a, b) => Number(a.price || 0) - Number(b.price || 0)
			);
		}

		if (orden === 'stock_mayor') {
			resultado.sort(
				(a, b) => Number(stockEditado[b.id] || 0) -
					Number(stockEditado[a.id] || 0)
			);
		}

		if (orden === 'stock_menor') {
			resultado.sort(
				(a, b) => Number(stockEditado[a.id] || 0) -
					Number(stockEditado[b.id] || 0)
			);
		}

		return resultado;
	});

	// ==========================================
	// ESTADÍSTICAS
	// ==========================================

	let totalUnidades = $derived(
		productos.reduce(
			(total, p) => total + Number(p.stock || 0),
			0
		)
	);

	let productosAgotados = $derived(
		productos.filter((p) => Number(p.stock) === 0).length
	);

	let productosStockBajo = $derived(
		productos.filter(
			(p) => Number(p.stock) > 0 && Number(p.stock) <= 5
		).length
	);

	let cambiosPendientes = $derived(
		productos.filter((p) => tieneCambios(p)).length
	);

	let valorInventario = $derived(
		productos.reduce(
			(total, p) =>
				total + Number(p.price || 0) * Number(p.stock || 0),
			0
		)
	);

	function moneda(valor) {
		return Number(valor || 0).toLocaleString('es-DO', {
			minimumFractionDigits: 2,
			maximumFractionDigits: 2
		});
	}

	// ==========================================
	// EXPORTAR INVENTARIO A CSV
	// ==========================================

	function exportarCSV() {
		if (productos.length === 0) {
			error = 'No hay productos para exportar.';
			return;
		}

		const encabezados = [
			'Producto',
			'Descripcion',
			'Precio',
			'Stock',
			'Estado'
		];

		const filas = productos.map((p) => [
			p.name,
			p.description || '',
			p.price || 0,
			p.stock || 0,
			p.is_active ? 'Activo' : 'Inactivo'
		]);

		const escapar = (valor) =>
			'"' + String(valor ?? '').replaceAll('"', '""') + '"';

		const contenido = [
			encabezados,
			...filas
		].map((fila) => fila.map(escapar).join(';')).join('\n');

		const archivo = new Blob(
			['\uFEFF' + contenido],
			{ type: 'text/csv;charset=utf-8;' }
		);

		const url = URL.createObjectURL(archivo);
		const enlace = document.createElement('a');

		enlace.href = url;
		enlace.download = 'inventario-nexbyte.csv';
		document.body.appendChild(enlace);
		enlace.click();
		enlace.remove();

		URL.revokeObjectURL(url);
		mensaje = 'Inventario exportado correctamente.';
	}

	// ==========================================
	// CERRAR SESIÓN
	// ==========================================

	async function cerrarSesion() {
		const { error: logoutError } = await supabase.auth.signOut();

		if (logoutError) {
			error = 'No se pudo cerrar la sesión.';
			return;
		}

		if (canalProductos) {
			await supabase.removeChannel(canalProductos);
			canalProductos = null;
		}

		user = null;
		perfil = null;
		productos = [];
		catalogoProductos = [];
		productoSugerenciaId = '';
		textoSugerencia = '';
		stockEditado = {};
		email = '';
		password = '';
		error = '';
		mensaje = '';

		await goto('/');
	}
</script>

<svelte:head>
	<title>Extranet de Proveedores | NEXBYTE STORE</title>
	<meta
		name="description"
		content="Panel de gestión de inventario para proveedores de NEXBYTE STORE."
	/>
</svelte:head>

{#if cargando}
	<div class="cargando">
		<div class="spinner"></div>
		<h2>Preparando tu Extranet</h2>
		<p>Comprobando tu cuenta y cargando información...</p>
	</div>

{:else if user && perfil?.role !== 'proveedor'}
	<main class="no-autorizado">
		<div class="no-autorizado-card">
			<div class="no-autorizado-icon">!</div>
			<p class="etiqueta">ACCESO RESTRINGIDO</p>
			<h1>Esta área es exclusiva para proveedores</h1>
			<p>
				Tu sesión sigue abierta, pero tu cuenta no tiene permisos
				para entrar al Extranet.
			</p>

			{#if perfil?.role === 'empleado'}
				<button onclick={() => goto('/intranet')}>
					Ir a Intranet
				</button>
			{:else if perfil?.role === 'admin'}
				<button onclick={() => goto('/admin')}>
					Ir al panel de administración
				</button>
			{:else}
				<button onclick={() => goto('/')}>
					Volver a la tienda
				</button>
			{/if}

			<button class="cerrar-alterno" onclick={cerrarSesion}>
				Cerrar sesión
			</button>
		</div>
	</main>

{:else if !user}

	<!-- =====================================
	     LOGIN DE PROVEEDORES
	====================================== -->

	<main class="login-page">
		<section class="login-brand">
			<a href="/" class="logo">
				NEXBYTE<span>STORE</span>
			</a>

			<div class="brand-content">
				<div class="brand-icon">N</div>
				<p class="brand-label">PORTAL EMPRESARIAL</p>

				<h1>
					Bienvenido al
					<span>Extranet de NEXBYTE</span>
				</h1>

				<p class="brand-description">
					Un espacio exclusivo para nuestros proveedores.
					Gestiona tus productos, consulta tus existencias
					y mantén actualizada tu información.
				</p>

				<div class="brand-footer">
					<span class="online-dot"></span>
					Plataforma para proveedores autorizados
				</div>
			</div>

			<p class="copyright">
				© 2026 NEXBYTE STORE. Todos los derechos reservados.
			</p>
		</section>

		<section class="login-side">
			<div class="login-box">
				<div class="login-icon">↗</div>
				<p class="login-label">ACCESO DE PROVEEDORES</p>
				<h2>Iniciar sesión</h2>

				<p class="login-description">
					Ingresa con las credenciales que te proporcionó
					el administrador de NEXBYTE STORE.
				</p>

				{#if error}
					<div class="alerta">{error}</div>
				{/if}

				<form onsubmit={(e) => {
					e.preventDefault();
					iniciarSesion();
				}}>
					<label for="email">Correo electrónico</label>
					<input
						id="email"
						type="email"
						placeholder="proveedor@empresa.com"
						bind:value={email}
						autocomplete="username"
						required
					/>

					<label for="password">Contraseña</label>
					<input
						id="password"
						type="password"
						placeholder="Introduce tu contraseña"
						bind:value={password}
						autocomplete="current-password"
						required
					/>

					<button class="login-button" type="submit" disabled={ingresando}>
						{ingresando ? 'Verificando acceso...' : 'Acceder al Extranet'}
						<span>→</span>
					</button>
				</form>

				<div class="security-note">
					Acceso privado para proveedores autorizados
				</div>

				<div class="register-note">
					<strong>¿No tienes una cuenta?</strong>
					<p>
						El acceso es administrado exclusivamente por
						NEXBYTE STORE. Contacta al administrador para
						recibir tus credenciales.
					</p>
				</div>

				<a href="/" class="back-link">← Volver a la tienda</a>
			</div>
		</section>
	</main>

{:else}

	<!-- =====================================
	     PANEL PRINCIPAL DEL PROVEEDOR
	====================================== -->

	<div class="dashboard">
		<header class="topbar">
			<a href="/" class="logo">
				NEXBYTE<span>STORE</span>
			</a>

			<div class="topbar-right">
				<div class="account">
					<div class="avatar">
						{(perfil?.full_name || 'P').charAt(0).toUpperCase()}
					</div>
					<div>
						<strong>{perfil?.full_name || 'Proveedor'}</strong>
						<small>Proveedor autorizado</small>
					</div>
				</div>

				<button class="logout" onclick={cerrarSesion}>
					Cerrar sesión
				</button>
			</div>
		</header>

		<main class="dashboard-main">
			<section class="welcome">
				<div>
					<p class="dashboard-label">EXTRANET / PANEL PRINCIPAL</p>
					<h1>Bienvenido, {perfil?.full_name || 'Proveedor'}</h1>
					<p>
						Administra tus productos y mantén actualizado
						tu inventario en NEXBYTE STORE.
					</p>
				</div>
				<div class="welcome-icon">N</div>
			</section>

			{#if error}
				<div class="alerta">{error}</div>
			{/if}

			{#if mensaje}
				<div class="success">{mensaje}</div>
			{/if}

			<!-- ESTADÍSTICAS -->

			<section class="stats">
				<article class="stat-card">
					<div class="stat-icon orange">▦</div>
					<div>
						<span>Productos asignados</span>
						<strong>{productos.length}</strong>
					</div>
				</article>

				<article class="stat-card">
					<div class="stat-icon blue">▤</div>
					<div>
						<span>Unidades en inventario</span>
						<strong>{totalUnidades.toLocaleString('es-DO')}</strong>
					</div>
				</article>

				<article class="stat-card">
					<div class="stat-icon red">!</div>
					<div>
						<span>Productos agotados</span>
						<strong>{productosAgotados}</strong>
					</div>
				</article>

				<article class="stat-card">
					<div class="stat-icon yellow">↓</div>
					<div>
						<span>Stock bajo</span>
						<strong>{productosStockBajo}</strong>
					</div>
				</article>

				<article class="stat-card">
					<div class="stat-icon green">$</div>
					<div>
						<span>Valor del inventario</span>
						<strong>RD$ {moneda(valorInventario)}</strong>
					</div>
				</article>

				<article class="stat-card">
					<div class="stat-icon purple">✓</div>
					<div>
						<span>Cambios pendientes</span>
						<strong>{cambiosPendientes}</strong>
					</div>
				</article>
			</section>

			<!-- INVENTARIO -->

			<section class="inventory">
				<div class="inventory-heading">
					<div>
						<p class="dashboard-label">GESTIÓN DE PRODUCTOS</p>
						<h2>Mi inventario</h2>
						<p>Consulta, busca y actualiza las existencias de tus productos.</p>
					</div>

					<div class="heading-actions">
						<button
							class="refresh"
							onclick={cargarProductos}
							disabled={actualizando}
						>
							{actualizando ? 'Actualizando...' : '↻ Actualizar'}
						</button>

						<button class="export" onclick={exportarCSV}>
							↓ Exportar CSV
						</button>
					</div>
				</div>

				<!-- BÚSQUEDA Y FILTROS -->

				<div class="filters">
					<input
						class="search"
						type="search"
						placeholder="Buscar por nombre o descripción..."
						bind:value={busqueda}
					/>

					<select bind:value={filtro} aria-label="Filtrar productos">
						<option value="todos">Todos los productos</option>
						<option value="disponibles">Disponibles</option>
						<option value="stock_bajo">Stock bajo</option>
						<option value="agotados">Agotados</option>
						<option value="inactivos">Inactivos</option>
					</select>

					<select bind:value={orden} aria-label="Ordenar productos">
						<option value="nombre">Ordenar por nombre</option>
						<option value="precio_mayor">Precio: mayor a menor</option>
						<option value="precio_menor">Precio: menor a mayor</option>
						<option value="stock_mayor">Stock: mayor a menor</option>
						<option value="stock_menor">Stock: menor a mayor</option>
					</select>
				</div>

				{#if cambiosPendientes > 0}
					<div class="pending-bar">
						<span>
							Tienes {cambiosPendientes} producto(s) con cambios sin guardar.
						</span>
						<button onclick={guardarTodos} disabled={actualizando}>
							{actualizando ? 'Guardando...' : 'Guardar todos los cambios'}
						</button>
					</div>
				{/if}

				{#if productos.length === 0}
					<div class="empty">
						<div class="empty-icon">▦</div>
						<h3>No tienes productos asignados</h3>
						<p>
							Cuando el administrador te asigne productos,
							aparecerán en esta sección.
						</p>
					</div>

				{:else if productosFiltrados.length === 0}
					<div class="empty">
						<div class="empty-icon">⌕</div>
						<h3>No se encontraron productos</h3>
						<p>Prueba con otra búsqueda o cambia los filtros.</p>
						<button class="refresh" onclick={() => {
							busqueda = '';
							filtro = 'todos';
						}}>
							Limpiar filtros
						</button>
					</div>

				{:else}
					<p class="results-count">
						Mostrando {productosFiltrados.length} de {productos.length} productos
					</p>

					<div class="inventory-list">
						{#each productosFiltrados as producto (producto.id)}
							{@const imagenProducto = obtenerUrlImagenActual(producto)}
							<article class="inventory-item">
								<div class="inventory-product">
									<div class="inventory-image">
										{#if imagenProducto}
											<img src={imagenProducto} alt={producto.name} loading="lazy" onerror={() => manejarErrorImagen(producto)} />
										{:else}
											<div class="product-placeholder" title={obtenerEtiquetaImagen(producto)}>N</div>
										{/if}
									</div>
									<div class="inventory-product-info">
										<span class="inventory-code">PRODUCTO DEL PROVEEDOR</span>
										<h3>{producto.name}</h3>
										<p>{producto.description || 'Sin descripción disponible.'}</p>
										<button class="detail-link" onclick={() => mostrarDetalles = mostrarDetalles === producto.id ? '' : producto.id}>
											{mostrarDetalles === producto.id ? 'Ocultar detalles' : 'Ver detalles'}
										</button>
									</div>
								</div>
								<div class="inventory-price">
									<span>PRECIO</span>
									<strong>RD$ {moneda(producto.price)}</strong>
								</div>
								<div class="inventory-stock">
									<label for={'stock-' + producto.id}>EXISTENCIAS</label>
									<input id={'stock-' + producto.id} class="stock-input" type="number" min="0" step="1" value={stockEditado[producto.id] ?? ''} aria-label={'Existencias de ' + producto.name} onchange={(e) => cambiarStock(producto.id, e.currentTarget.value)} />
								</div>
								<div class="inventory-status">
									{#if !producto.is_active}
										<span class="status inactive">Inactivo</span>
									{:else if !stockValido(stockEditado[producto.id])}
										<span class="status inactive">Cantidad inválida</span>
									{:else if Number(stockEditado[producto.id]) === 0}
										<span class="status empty-status">Agotado</span>
									{:else if Number(stockEditado[producto.id]) <= 5}
										<span class="status low">Stock bajo</span>
									{:else}
										<span class="status active">Disponible</span>
									{/if}
									{#if tieneCambios(producto)}<small class="modified">Cambios sin guardar</small>{/if}
								</div>
								<div class="inventory-actions">
									<button class="save-button" disabled={guardando === producto.id || !tieneCambios(producto) || !stockValido(stockEditado[producto.id])} onclick={() => actualizarStock(producto)}>
										{guardando === producto.id ? 'Guardando...' : 'Guardar stock'}
									</button>
								</div>
								{#if mostrarDetalles === producto.id}
									<div class="inventory-details">
										<strong>Información del producto</strong>
										<p><b>Nombre:</b> {producto.name}</p>
										<p><b>Descripción:</b> {producto.description || 'No disponible'}</p>
										<p><b>Precio:</b> RD$ {moneda(producto.price)}</p>
										<p><b>Estado:</b> {producto.is_active ? 'Activo' : 'Inactivo'}</p>
									</div>
								{/if}
							</article>
						{/each}
					</div>
				{/if}
			</section>

			<!-- CATÁLOGO GENERAL Y SUGERENCIAS -->

			<section class="catalog-section">
				<div class="catalog-heading">
					<div>
						<p class="dashboard-label">CATÁLOGO DE NEXBYTE STORE</p>
						<h2>Productos disponibles</h2>
						<p>Consulta los productos activos de la tienda y envía recomendaciones al administrador.</p>
					</div>
					<button class="refresh" onclick={cargarCatalogoProductos}>↻ Actualizar catálogo</button>
				</div>

				{#if catalogoProductos.length === 0}
					<div class="catalog-empty">
						<h3>No hay productos disponibles para mostrar</h3>
						<p>Cuando existan productos activos y tu cuenta tenga permiso de lectura, aparecerán aquí.</p>
					</div>
				{:else}
					<div class="catalog-grid">
						{#each catalogoProductos as productoCatalogo (productoCatalogo.id)}
							{@const imagenCatalogo = obtenerUrlImagenActual(productoCatalogo)}
								<article class="catalog-card">
								{#if imagenCatalogo}
									<img
										src={imagenCatalogo}
										alt={productoCatalogo.name}
										loading="lazy"
										onerror={() => manejarErrorImagen(productoCatalogo)}
									/>
								{:else}
									<div class="catalog-placeholder" title={obtenerEtiquetaImagen(productoCatalogo)}>
										<span>N</span>
										<small>{obtenerEtiquetaImagen(productoCatalogo)}</small>
									</div>
								{/if}
								<div class="catalog-card-content">
									<span class="catalog-status">Producto activo</span>
									<h3>{productoCatalogo.name}</h3>
									<p>{productoCatalogo.description || 'Sin descripción disponible.'}</p>
									<div class="catalog-meta">
										<strong>RD$ {moneda(productoCatalogo.price)}</strong>
										<span>Stock: {Number(productoCatalogo.stock || 0)}</span>
									</div>

									{#if productoSugerenciaId === productoCatalogo.id}
										<div class="suggestion-form">
											<label for={'suggestion-' + productoCatalogo.id}>Tu sugerencia para este producto</label>
											<textarea
												id={'suggestion-' + productoCatalogo.id}
												bind:value={textoSugerencia}
												maxlength="1000"
												placeholder="Ej.: recomiendo mejorar la descripción, revisar el precio o reponer existencias..."
											></textarea>
											<small>{textoSugerencia.length}/1000 caracteres</small>
											<div class="suggestion-actions">
												<button class="suggestion-send" onclick={() => enviarSugerencia(productoCatalogo)} disabled={enviandoSugerencia}>
													{enviandoSugerencia ? 'Enviando...' : 'Enviar sugerencia'}
												</button>
												<button class="suggestion-cancel" onclick={() => { productoSugerenciaId = ''; textoSugerencia = ''; }}>Cancelar</button>
											</div>
										</div>
									{:else}
										<button class="suggestion-open" onclick={() => { productoSugerenciaId = productoCatalogo.id; textoSugerencia = ''; error = ''; }}>
											✉ Enviar sugerencia
										</button>
									{/if}
								</div>
							</article>
						{/each}
					</div>
				{/if}
			</section>

			<footer class="dashboard-footer">
				NEXBYTE STORE · EXTRANET DE PROVEEDORES
				<span>Portal de gestión de inventario</span>
			</footer>
		</main>
	</div>
{/if}

<style>
	:global(*) {
		box-sizing: border-box;
	}

	:global(body) {
		margin: 0;
		font-family: Arial, Helvetica, sans-serif;
		color: #20232b;
		background: #f5f6f8;
	}

	:global(button), :global(input), :global(select) {
		font: inherit;
	}

	.logo {
		font-size: 23px;
		font-weight: 900;
		color: #fff;
		text-decoration: none;
		letter-spacing: -1px;
	}

	.logo span {
		color: #f47732;
	}

	/* CARGA */

	.cargando {
		min-height: 100vh;
		display: flex;
		flex-direction: column;
		align-items: center;
		justify-content: center;
		color: #777;
		gap: 12px;
		text-align: center;
	}

	.spinner {
		width: 38px;
		height: 38px;
		border: 3px solid #eee;
		border-top-color: #f47732;
		border-radius: 50%;
		animation: girar .8s linear infinite;
	}

	@keyframes girar {
		to { transform: rotate(360deg); }
	}

	/* LOGIN */

	.login-page {
		min-height: 100vh;
		display: grid;
		grid-template-columns: 1fr 1fr;
		background: white;
	}

	.login-brand {
		position: relative;
		background: #151922;
		color: white;
		padding: 45px 9%;
		display: flex;
		flex-direction: column;
		justify-content: space-between;
		overflow: hidden;
	}

	.login-brand::before {
		content: '';
		position: absolute;
		width: 420px;
		height: 420px;
		border: 1px solid #ffffff12;
		border-radius: 50%;
		right: -170px;
		bottom: -160px;
		box-shadow: 0 0 0 45px #ffffff06, 0 0 0 90px #ffffff04;
	}

	.brand-content {
		max-width: 510px;
		position: relative;
		z-index: 1;
		margin: 65px 0;
	}

	.brand-icon {
		width: 55px;
		height: 55px;
		display: grid;
		place-items: center;
		background: #f47732;
		color: white;
		border-radius: 12px;
		font-size: 27px;
		font-weight: 900;
		margin-bottom: 35px;
	}

	.brand-label, .login-label {
		color: #f47732;
		font-size: 11px;
		font-weight: bold;
		letter-spacing: 2px;
	}

	.brand-content h1 {
		font-size: clamp(34px, 4vw, 53px);
		line-height: 1.13;
		margin: 18px 0;
	}

	.brand-content h1 span {
		color: #f47732;
		display: block;
	}

	.brand-description {
		color: #aeb4c0;
		line-height: 1.8;
		font-size: 15px;
		max-width: 450px;
	}

	.brand-footer {
		margin-top: 55px;
		font-size: 12px;
		color: #c3c7cf;
	}

	.online-dot {
		display: inline-block;
		width: 8px;
		height: 8px;
		background: #35c982;
		border-radius: 50%;
		margin-right: 8px;
	}

	.copyright {
		color: #858b96;
		font-size: 11px;
		position: relative;
		z-index: 1;
	}

	.login-side {
		display: grid;
		place-items: center;
		padding: 45px 25px;
	}

	.login-box {
		width: 100%;
		max-width: 420px;
	}

	.login-icon {
		width: 48px;
		height: 48px;
		background: #fff0e7;
		color: #f47732;
		display: grid;
		place-items: center;
		border-radius: 12px;
		font-size: 27px;
		font-weight: bold;
	}

	.login-label {
		margin-top: 30px;
	}

	.login-box h2 {
		font-size: 32px;
		margin: 10px 0;
	}

	.login-description {
		color: #858b96;
		font-size: 14px;
		line-height: 1.7;
		margin-bottom: 30px;
	}

	.login-box label {
		display: block;
		font-size: 13px;
		font-weight: bold;
		margin: 20px 0 9px;
	}

	.login-box input {
		width: 100%;
		padding: 14px;
		border: 1px solid #e0e2e6;
		border-radius: 8px;
		outline: none;
		background: #fafafa;
		font-size: 14px;
	}

	.login-box input:focus {
		border-color: #f47732;
		background: white;
	}

	.login-button {
		margin-top: 28px;
		width: 100%;
		padding: 15px;
		border: none;
		border-radius: 8px;
		background: #f47732;
		color: white;
		font-weight: bold;
		cursor: pointer;
		display: flex;
		justify-content: space-between;
		align-items: center;
	}

	.login-button:hover {
		background: #df6425;
	}

	.login-button:disabled {
		opacity: .6;
		cursor: not-allowed;
	}

	.security-note {
		text-align: center;
		color: #858b96;
		font-size: 12px;
		margin-top: 23px;
	}

	.register-note {
		margin-top: 30px;
		padding: 18px;
		border-radius: 8px;
		background: #f6f7f9;
		font-size: 12px;
		line-height: 1.6;
	}

	.register-note p {
		color: #777e89;
		margin-bottom: 0;
	}

	.back-link {
		display: block;
		text-align: center;
		margin-top: 28px;
		color: #777e89;
		text-decoration: none;
		font-size: 13px;
	}

	.back-link:hover {
		color: #f47732;
	}

	/* MENSAJES */

	.alerta {
		background: #fff0ee;
		color: #b42318;
		border: 1px solid #ffd6d1;
		padding: 14px;
		border-radius: 8px;
		font-size: 13px;
		margin: 18px 0;
		line-height: 1.5;
	}

	.success {
		background: #e9f8ef;
		color: #16834b;
		border: 1px solid #c9ecd7;
		padding: 14px;
		border-radius: 8px;
		margin-bottom: 20px;
		font-size: 13px;
	}

	/* ACCESO NO AUTORIZADO */

	.no-autorizado {
		min-height: 100vh;
		display: grid;
		place-items: center;
		padding: 25px;
		background: #f5f6f8;
	}

	.no-autorizado-card {
		width: 100%;
		max-width: 500px;
		background: white;
		padding: 40px;
		border-radius: 15px;
		text-align: center;
		box-shadow: 0 8px 35px #17203310;
	}

	.no-autorizado-icon {
		margin: auto;
		width: 55px;
		height: 55px;
		border-radius: 50%;
		background: #fff0e7;
		color: #f47732;
		display: grid;
		place-items: center;
		font-size: 28px;
		font-weight: bold;
	}

	.etiqueta {
		color: #f47732;
		font-size: 11px;
		font-weight: bold;
		letter-spacing: 2px;
		margin-top: 25px;
	}

	.no-autorizado-card p:not(.etiqueta) {
		color: #777e89;
		font-size: 14px;
		line-height: 1.7;
	}

	.no-autorizado-card button {
		display: block;
		width: 100%;
		padding: 13px;
		margin-top: 18px;
		border: none;
		border-radius: 8px;
		background: #f47732;
		color: white;
		font-weight: bold;
		cursor: pointer;
	}

	.no-autorizado-card .cerrar-alterno {
		background: #252b36;
	}

	/* DASHBOARD */

	.dashboard {
		min-height: 100vh;
		background: #f5f6f8;
	}

	.topbar {
		background: #151922;
		padding: 18px 6%;
		display: flex;
		align-items: center;
		justify-content: space-between;
		color: white;
	}

	.topbar-right {
		display: flex;
		align-items: center;
		gap: 25px;
	}

	.account {
		display: flex;
		align-items: center;
		gap: 10px;
	}

	.account strong, .account small {
		display: block;
	}

	.account strong {
		font-size: 13px;
	}

	.account small {
		font-size: 11px;
		color: #aeb4c0;
		margin-top: 4px;
	}

	.avatar {
		width: 38px;
		height: 38px;
		display: grid;
		place-items: center;
		background: #f47732;
		border-radius: 50%;
		font-weight: bold;
	}

	.logout {
		background: transparent;
		color: white;
		border: 1px solid #454a55;
		padding: 10px 15px;
		border-radius: 7px;
		cursor: pointer;
	}

	.logout:hover {
		background: #292f3a;
	}

	.dashboard-main {
		max-width: 1350px;
		margin: 0 auto;
		padding: 40px 25px;
	}

	.welcome {
		background: #202938;
		border-radius: 14px;
		padding: 35px;
		color: white;
		display: flex;
		justify-content: space-between;
		align-items: center;
		margin-bottom: 25px;
	}

	.dashboard-label {
		color: #f47732;
		font-size: 11px;
		font-weight: bold;
		letter-spacing: 2px;
	}

	.welcome h1 {
		font-size: 29px;
		margin: 12px 0;
	}

	.welcome p:last-child {
		color: #b9c0cb;
		font-size: 14px;
		line-height: 1.6;
	}

	.welcome-icon {
		width: 85px;
		height: 85px;
		background: #f47732;
		display: grid;
		place-items: center;
		border-radius: 18px;
		font-size: 43px;
		font-weight: 900;
	}

	/* ESTADÍSTICAS */

	.stats {
		display: grid;
		grid-template-columns: repeat(3, 1fr);
		gap: 18px;
		margin-bottom: 28px;
	}

	.stat-card {
		background: white;
		border-radius: 11px;
		padding: 22px;
		display: flex;
		align-items: center;
		gap: 16px;
		box-shadow: 0 4px 18px #17203308;
		min-width: 0;
	}

	.stat-icon {
		flex-shrink: 0;
		width: 45px;
		height: 45px;
		border-radius: 10px;
		display: grid;
		place-items: center;
		font-size: 22px;
		font-weight: bold;
	}

	.orange { background: #fff0e7; color: #f47732; }
	.blue { background: #eaf1ff; color: #4775d1; }
	.red { background: #ffeded; color: #d94e4e; }
	.yellow { background: #fff5d9; color: #b47c12; }
	.green { background: #e8f7ee; color: #16834b; }
	.purple { background: #f1eaff; color: #8054c9; }

	.stat-card span, .stat-card strong {
		display: block;
	}

	.stat-card span {
		color: #858b96;
		font-size: 12px;
	}

	.stat-card strong {
		font-size: 22px;
		margin-top: 5px;
		overflow-wrap: anywhere;
	}

	/* INVENTARIO */

	.inventory {
		background: white;
		padding: 25px;
		border-radius: 12px;
		box-shadow: 0 4px 18px #17203308;
	}

	.inventory-heading {
		display: flex;
		justify-content: space-between;
		align-items: center;
		gap: 15px;
		margin-bottom: 25px;
	}

	.inventory-heading h2 {
		font-size: 22px;
		margin: 7px 0;
	}

	.inventory-heading p:not(.dashboard-label) {
		color: #858b96;
		font-size: 13px;
		margin: 0;
	}

	.heading-actions {
		display: flex;
		gap: 10px;
		flex-wrap: wrap;
	}

	.refresh, .export {
		border: 1px solid #e5e6e9;
		background: white;
		padding: 10px 15px;
		border-radius: 7px;
		cursor: pointer;
		font-size: 12px;
		font-weight: bold;
	}

	.refresh:hover {
		border-color: #f47732;
		color: #f47732;
	}

	.export {
		background: #202938;
		color: white;
		border-color: #202938;
	}

	.export:hover {
		background: #f47732;
		border-color: #f47732;
	}

	.refresh:disabled {
		opacity: .6;
		cursor: wait;
	}

	/* FILTROS */

	.filters {
		display: grid;
		grid-template-columns: 2fr 1fr 1fr;
		gap: 12px;
		margin-bottom: 18px;
	}

	.filters input, .filters select {
		width: 100%;
		min-width: 0;
		padding: 12px;
		border: 1px solid #e1e4e9;
		border-radius: 7px;
		background: #fafbfc;
		color: #333;
		outline: none;
		font-size: 12px;
	}

	.filters input:focus, .filters select:focus {
		border-color: #f47732;
	}

	.pending-bar {
		background: #fff6e8;
		border: 1px solid #f6dfb8;
		border-radius: 8px;
		padding: 13px 15px;
		display: flex;
		align-items: center;
		justify-content: space-between;
		gap: 15px;
		margin-bottom: 18px;
		font-size: 12px;
		color: #875a14;
	}

	.pending-bar button {
		border: 0;
		background: #e87535;
		color: white;
		padding: 10px 13px;
		border-radius: 6px;
		font-weight: bold;
		cursor: pointer;
		white-space: nowrap;
	}

	.pending-bar button:disabled {
		opacity: .6;
		cursor: wait;
	}

	.results-count {
		font-size: 12px;
		color: #858b96;
		margin: 12px 0;
	}

	.table-container {
		overflow-x: auto;
	}

	table {
		width: 100%;
		border-collapse: collapse;
		min-width: 790px;
	}

	th, td {
		padding: 17px 12px;
		border-bottom: 1px solid #eee;
		text-align: left;
	}

	th {
		color: #858b96;
		font-size: 11px;
		text-transform: uppercase;
	}

	td {
		font-size: 13px;
	}

	.product-info {
		display: flex;
		align-items: center;
		gap: 12px;
		min-width: 230px;
	}

	.product-info img, .product-placeholder {
		width: 48px;
		height: 48px;
		object-fit: contain;
		border-radius: 7px;
		background: #f4f5f7;
		flex-shrink: 0;
	}

	.product-placeholder {
		display: grid;
		place-items: center;
		color: #f47732;
		font-weight: 900;
		font-size: 20px;
	}

	.product-info strong, .product-info small {
		display: block;
	}

	.product-info small {
		margin-top: 5px;
		color: #9298a3;
		max-width: 220px;
		line-height: 1.4;
	}

	.detail-link {
		margin-top: 7px;
		padding: 0;
		border: 0;
		background: none;
		color: #e87535;
		font-size: 11px;
		cursor: pointer;
	}

	.stock-input {
		width: 85px;
		padding: 9px;
		border: 1px solid #ddd;
		border-radius: 6px;
	}

	.stock-input:focus {
		outline: 1px solid #f47732;
		border-color: #f47732;
	}

	.status {
		display: inline-block;
		padding: 6px 10px;
		border-radius: 20px;
		font-size: 11px;
		white-space: nowrap;
	}

	.active { background: #e8f7ee; color: #16834b; }
	.low { background: #fff4dc; color: #a56a13; }
	.empty-status, .inactive { background: #fdebea; color: #b42318; }

	.modified {
		display: block;
		margin-top: 6px;
		font-size: 10px;
		color: #b47c12;
	}

	.save-button {
		background: #202938;
		color: white;
		border: none;
		padding: 9px 13px;
		border-radius: 6px;
		cursor: pointer;
		font-size: 12px;
	}

	.save-button:hover:not(:disabled) {
		background: #f47732;
	}

	.save-button:disabled {
		opacity: .4;
		cursor: not-allowed;
	}

	.details-row td {
		background: #fafbfc;
	}

	.details-content {
		padding: 8px 15px;
		color: #555;
		font-size: 12px;
		line-height: 1.6;
	}

	.details-content strong {
		color: #202938;
	}

	/* SIN PRODUCTOS */

	.empty {
		padding: 55px 20px;
		text-align: center;
	}

	.empty-icon {
		font-size: 40px;
		color: #f47732;
	}

	.empty h3 {
		margin-bottom: 8px;
	}

	.empty p {
		color: #858b96;
		font-size: 13px;
	}

	.dashboard-footer {
		text-align: center;
		color: #9298a3;
		font-size: 11px;
		margin-top: 30px;
		padding-bottom: 25px;
	}

	.dashboard-footer span {
		display: block;
		margin-top: 6px;
	}


	/* LISTA VISUAL DEL INVENTARIO DEL PROVEEDOR */
	.inventory-list { display: flex; flex-direction: column; gap: 13px; }
	.inventory-item { display: grid; grid-template-columns: minmax(260px, 1.7fr) minmax(125px, .7fr) minmax(125px, .65fr) minmax(115px, .65fr) auto; align-items: center; gap: 20px; padding: 17px; border: 1px solid #e9ebef; border-radius: 12px; background: #fff; transition: border-color .2s, box-shadow .2s; }
	.inventory-item:hover { border-color: #f4b18e; box-shadow: 0 5px 18px #1720330b; }
	.inventory-product { display: flex; align-items: center; gap: 15px; min-width: 0; }
	.inventory-image { width: 92px; height: 76px; flex: 0 0 92px; overflow: hidden; border-radius: 9px; background: #151922; border: 1px solid #e6e8ec; }
	.inventory-image img { width: 100%; height: 100%; object-fit: cover; display: block; }
	.inventory-product-info { min-width: 0; }
	.inventory-code, .inventory-price > span, .inventory-stock label { display: block; color: #9298a3; font-size: 9px; font-weight: 800; letter-spacing: 1px; margin-bottom: 6px; }
	.inventory-product-info h3 { font-size: 14px; color: #20232b; margin: 0 0 5px; overflow-wrap: anywhere; }
	.inventory-product-info p { font-size: 11px; line-height: 1.45; color: #777e89; margin: 0; display: -webkit-box; -webkit-line-clamp: 2; -webkit-box-orient: vertical; overflow: hidden; }
	.inventory-price strong { font-size: 14px; color: #20232b; white-space: nowrap; }
	.inventory-stock .stock-input { width: 100px; max-width: 100%; }
	.inventory-status { display: flex; flex-direction: column; align-items: flex-start; gap: 5px; }
	.inventory-actions .save-button { white-space: nowrap; padding: 10px 13px; }
	.inventory-details { grid-column: 1 / -1; padding: 13px 16px; background: #f8f9fb; border-left: 3px solid #f47732; border-radius: 7px; font-size: 12px; }
	.inventory-details p { color: #626977; margin: 7px 0 0; }
	.inventory-details strong { color: #20232b; }
	@media (max-width: 900px) { .inventory-item { grid-template-columns: minmax(0, 1fr) minmax(110px, .5fr) minmax(110px, .5fr); } .inventory-product { grid-column: 1 / -1; } .inventory-actions { justify-self: start; } }
	@media (max-width: 550px) { .inventory { padding: 18px; } .inventory-item { grid-template-columns: 1fr 1fr; gap: 14px; padding: 14px; } .inventory-product { grid-column: 1 / -1; align-items: flex-start; } .inventory-image { width: 78px; height: 68px; flex-basis: 78px; } .inventory-price, .inventory-stock, .inventory-status, .inventory-actions { min-width: 0; } .inventory-actions { grid-column: 1 / -1; } .inventory-actions .save-button { width: 100%; } }

	/* CATÁLOGO Y SUGERENCIAS */

	.catalog-section {
		margin-top: 28px;
		padding: 25px;
		background: white;
		border-radius: 12px;
		box-shadow: 0 4px 18px #17203308;
	}

	.catalog-heading {
		display: flex;
		justify-content: space-between;
		align-items: center;
		gap: 15px;
		margin-bottom: 22px;
	}

	.catalog-heading h2 { margin: 7px 0; font-size: 22px; }
	.catalog-heading p:not(.dashboard-label) { color: #858b96; font-size: 13px; }

	.catalog-grid {
		display: grid;
		grid-template-columns: repeat(auto-fill, minmax(230px, 1fr));
		gap: 17px;
	}

	.catalog-card {
		border: 1px solid #eceef1;
		border-radius: 10px;
		overflow: hidden;
		background: #fff;
	}

	.catalog-card > img, .catalog-placeholder {
		width: 100%;
		height: 155px;
		object-fit: contain;
		background: #f6f7f9;
	}

	.catalog-placeholder {
		display: flex;
		flex-direction: column;
		align-items: center;
		justify-content: center;
		gap: 4px;
		color: #f47732;
		font-size: 38px;
		font-weight: 900;
	}

	.catalog-placeholder small {
		font-size: 9px;
		letter-spacing: 1.3px;
		color: #858b96;
	}

	.catalog-card-content { padding: 15px; }
	.catalog-status {
		display: inline-block;
		padding: 5px 8px;
		border-radius: 20px;
		background: #e8f7ee;
		color: #16834b;
		font-size: 10px;
		font-weight: bold;
	}
	.catalog-card h3 { margin: 10px 0 6px; font-size: 16px; }
	.catalog-card p { min-height: 38px; color: #858b96; font-size: 12px; line-height: 1.5; }
	.catalog-meta { display: flex; justify-content: space-between; gap: 8px; margin: 13px 0; font-size: 12px; }
	.catalog-meta strong { color: #e87535; }
	.catalog-meta span { color: #777e89; }

	.suggestion-open, .suggestion-send {
		width: 100%;
		padding: 10px;
		border: 0;
		border-radius: 7px;
		background: #202938;
		color: white;
		font-weight: bold;
		font-size: 12px;
		cursor: pointer;
	}
	.suggestion-open:hover, .suggestion-send:hover:not(:disabled) { background: #f47732; }
	.suggestion-form { margin-top: 12px; }
	.suggestion-form label { display: block; margin-bottom: 7px; font-size: 12px; font-weight: bold; }
	.suggestion-form textarea {
		width: 100%;
		min-height: 95px;
		padding: 10px;
		border: 1px solid #dfe2e7;
		border-radius: 7px;
		font: inherit;
		font-size: 12px;
		resize: vertical;
	}
	.suggestion-form small { display: block; margin: 5px 0 10px; color: #858b96; text-align: right; font-size: 10px; }
	.suggestion-actions { display: flex; gap: 8px; }
	.suggestion-send { flex: 1; }
	.suggestion-send:disabled { opacity: .6; cursor: wait; }
	.suggestion-cancel {
		padding: 9px 11px;
		border: 1px solid #ddd;
		border-radius: 7px;
		background: white;
		cursor: pointer;
		font-size: 11px;
	}
	.catalog-empty { padding: 35px 15px; text-align: center; color: #858b96; }
	.catalog-empty h3 { color: #303744; }

	@media (max-width: 600px) {
		.catalog-section { padding: 18px; }
		.catalog-heading { align-items: flex-start; flex-direction: column; }
		.catalog-heading button { width: 100%; }
	}

	/* RESPONSIVE */

	@media (max-width: 1000px) {
		.stats {
			grid-template-columns: repeat(2, 1fr);
		}

		.filters {
			grid-template-columns: 1fr 1fr;
		}

		.filters .search {
			grid-column: 1 / -1;
		}
	}

	@media (max-width: 850px) {
		.login-page {
			grid-template-columns: 1fr;
		}

		.login-brand {
			min-height: 390px;
			padding: 30px;
		}

		.brand-content {
			margin: 55px 0 30px;
		}

		.login-side {
			padding: 45px 25px;
		}
	}

	@media (max-width: 600px) {
		.topbar {
			padding: 17px 20px;
			flex-wrap: wrap;
			gap: 18px;
		}

		.topbar-right {
			width: 100%;
			justify-content: space-between;
			gap: 10px;
		}

		.dashboard-main {
			padding: 25px 14px;
		}

		.welcome {
			padding: 25px;
		}

		.welcome-icon {
			display: none;
		}

		.welcome h1 {
			font-size: 24px;
		}

		.stats {
			grid-template-columns: 1fr;
		}

		.inventory {
			padding: 18px;
		}

		.inventory-heading {
			align-items: flex-start;
			flex-direction: column;
		}

		.heading-actions {
			width: 100%;
		}

		.filters {
			grid-template-columns: 1fr;
		}

		.filters .search {
			grid-column: auto;
		}

		.pending-bar {
			align-items: flex-start;
			flex-direction: column;
		}

		.pending-bar button {
			width: 100%;
		}

		.no-autorizado-card {
			padding: 28px 20px;
		}
	}
</style>