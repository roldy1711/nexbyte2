<script>
  import { onMount } from 'svelte';
  import { supabase } from '#lib/supabase';

  // ESTADOS
  let email = $state('');
  let password = $state('');
  let user = $state(null);
  let perfil = $state(null);
  let productos = $state([]);

  let cargando = $state(true);
  let ingresando = $state(false);
  let guardandoMovimiento = $state(false);

  let error = $state('');
  let mensaje = $state('');
  let busqueda = $state('');

  let productoSeleccionado = $state('');
  let tipoMovimiento = $state('entrada');
  let cantidadMovimiento = $state(1);
  let notaMovimiento = $state('');
  let mostrarFormulario = $state(false);

  // DATOS DERIVADOS
  let productosFiltrados = $derived(
    productos.filter((producto) =>
      producto.name?.toLowerCase().includes(busqueda.toLowerCase())
    )
  );

  let unidades = $derived(
    productos.reduce((total, producto) => total + Number(producto.stock || 0), 0)
  );

  let productosAgotados = $derived(
    productos.filter((producto) => Number(producto.stock) === 0).length
  );

  let productosBajos = $derived(
    productos.filter((producto) => {
      const stock = Number(producto.stock || 0);
      return stock > 0 && stock <= 5;
    }).length
  );

  // COMPROBAR SESIÓN
  onMount(async () => {
    try {
      const { data, error: sessionError } = await supabase.auth.getSession();
      if (sessionError) throw sessionError;
      if (data.session?.user) await verificarEmpleado(data.session.user);
    } catch (e) {
      console.error(e);
      error = 'No se pudo comprobar la sesión.';
    } finally {
      cargando = false;
    }
  });

  // VERIFICAR EMPLEADO
  async function verificarEmpleado(usuario) {
    error = '';

    const { data: datosPerfil, error: errorPerfil } = await supabase
      .from('profiles')
      .select('id, full_name, role')
      .eq('id', usuario.id)
      .single();

    if (errorPerfil || datosPerfil?.role !== 'empleado') {
      await supabase.auth.signOut();
      user = null;
      perfil = null;
      productos = [];
      error = 'Esta cuenta no está autorizada para acceder a la Intranet.';
      return false;
    }

    user = usuario;
    perfil = datosPerfil;
    await cargarInventario();
    return true;
  }

  // INICIAR SESIÓN
  async function iniciarSesion() {
    error = '';
    mensaje = '';

    if (!email.trim() || !password) {
      error = 'Por favor, completa todos los campos.';
      return;
    }

    ingresando = true;
    try {
      const { data, error: loginError } = await supabase.auth.signInWithPassword({
        email: email.trim(),
        password
      });

      if (loginError || !data.user) {
        error = 'Correo electrónico o contraseña incorrectos.';
        return;
      }

      const autorizado = await verificarEmpleado(data.user);
      if (!autorizado) password = '';
    } catch (e) {
      console.error(e);
      error = 'Ocurrió un problema al iniciar sesión.';
    } finally {
      ingresando = false;
    }
  }

  // CARGAR INVENTARIO
  async function cargarInventario() {
    const { data, error: consultaError } = await supabase
      .from('products')
      .select('id, name, description, price, stock, is_active, created_at')
      .order('name');

    if (consultaError) {
      console.error(consultaError);
      error = 'No se pudo cargar el inventario. Inténtalo nuevamente.';
      productos = [];
      return;
    }

    productos = data || [];
  }

  // REGISTRAR ENTRADA O SALIDA
  async function registrarMovimiento() {
    error = '';
    mensaje = '';

    if (!productoSeleccionado) {
      error = 'Selecciona un producto.';
      return;
    }

    const cantidad = Number(cantidadMovimiento);
    if (!Number.isInteger(cantidad) || cantidad <= 0) {
      error = 'Introduce una cantidad válida.';
      return;
    }

    guardandoMovimiento = true;

    try {
      const { error: movimientoError } = await supabase.rpc(
        'registrar_movimiento_inventario',
        {
          p_producto_id: productoSeleccionado,
          p_tipo: tipoMovimiento,
          p_cantidad: cantidad,
          p_nota: notaMovimiento.trim() || null
        }
      );

      if (movimientoError) throw movimientoError;

      mensaje = tipoMovimiento === 'entrada'
        ? 'Entrada registrada correctamente.'
        : 'Salida registrada correctamente.';

      productoSeleccionado = '';
      cantidadMovimiento = 1;
      notaMovimiento = '';
      mostrarFormulario = false;

      await cargarInventario();
    } catch (e) {
      console.error(e);
      error = e.message || 'No se pudo registrar el movimiento.';
    } finally {
      guardandoMovimiento = false;
    }
  }

  // DESCARGAR TODO EL INVENTARIO EN CSV
  function exportarInventario() {
    error = '';
    mensaje = '';

    if (!productos.length) {
      error = 'No hay productos para exportar.';
      return;
    }

    const encabezados = [
      'Producto',
      'Descripción',
      'Precio',
      'Existencias',
      'Disponibilidad'
    ];

    const filas = productos.map((producto) => [
      producto.name || '',
      producto.description || '',
      producto.price ?? 0,
      producto.stock ?? 0,
      !producto.is_active
        ? 'Inactivo'
        : Number(producto.stock) === 0
          ? 'Agotado'
          : Number(producto.stock) <= 5
            ? 'Stock bajo'
            : 'Disponible'
    ]);

    const contenido = [encabezados, ...filas]
      .map((fila) =>
        fila.map((valor) => `"${String(valor).replaceAll('"', '""')}"`).join(',')
      )
      .join('\r\n');

    const archivo = new Blob(['\uFEFF' + contenido], {
      type: 'text/csv;charset=utf-8;'
    });

    const url = URL.createObjectURL(archivo);
    const enlace = document.createElement('a');
    enlace.href = url;
    enlace.download = 'inventario-nexbyte.csv';
    document.body.appendChild(enlace);
    enlace.click();
    enlace.remove();

    // Se revoca después de iniciar la descarga para evitar interrumpirla.
    setTimeout(() => URL.revokeObjectURL(url), 1000);
    mensaje = 'La descarga del inventario se ha iniciado.';
  }

  // CERRAR FORMULARIO
  function abrirFormulario(tipo) {
    error = '';
    mensaje = '';
    tipoMovimiento = tipo;
    productoSeleccionado = '';
    cantidadMovimiento = 1;
    notaMovimiento = '';
    mostrarFormulario = true;
  }

  // CERRAR SESIÓN
  async function cerrarSesion() {
    const { error: logoutError } = await supabase.auth.signOut();

    if (logoutError) {
      error = 'No se pudo cerrar la sesión.';
      return;
    }

    user = null;
    perfil = null;
    productos = [];
    email = '';
    password = '';
    busqueda = '';
    error = '';
    mensaje = '';
    mostrarFormulario = false;
  }
</script>

<svelte:head>
  <title>Intranet de Empleados | NEXBYTE STORE</title>
  <meta name="description" content="Portal interno exclusivo para empleados de NEXBYTE STORE." />
</svelte:head>

{#if cargando}
  <div class="cargando">
    <div class="spinner"></div>
    <p>Preparando el portal interno...</p>
  </div>
{:else if !user}
  <!-- LOGIN EXCLUSIVO DE EMPLEADOS -->
  <main class="login-page">
    <section class="login-brand">
      <a href="/" class="logo">NEXBYTE<span>STORE</span></a>

      <div class="brand-content">
        <div class="brand-icon">N</div>
        <p class="brand-label">SISTEMA INTERNO EMPRESARIAL</p>
        <h1>Bienvenido a la <span>Intranet de NEXBYTE</span></h1>
        <p class="brand-description">
          El espacio de trabajo de nuestro equipo. Consulta el inventario,
          revisa las existencias y mantente al tanto de los productos de nuestra tienda.
        </p>
        <div class="brand-footer">
          <span class="online-dot"></span>
          Plataforma privada para empleados autorizados
        </div>
      </div>

      <p class="copyright">© 2026 NEXBYTE STORE. Todos los derechos reservados.</p>
    </section>

    <section class="login-side">
      <div class="login-box">
        <div class="login-icon"><span>▣</span></div>
        <p class="login-label">ACCESO DE EMPLEADOS</p>
        <h2>Iniciar sesión</h2>
        <p class="login-description">
          Ingresa con las credenciales que te proporcionó el administrador de NEXBYTE STORE.
        </p>

        {#if error}
          <div class="alerta"><span>!</span>{error}</div>
        {/if}

        <form onsubmit={(e) => { e.preventDefault(); iniciarSesion(); }}>
          <label for="email">Correo electrónico</label>
          <div class="input-container">
            <span class="input-icon">✉</span>
            <input
              id="email"
              type="email"
              placeholder="empleado@empresa.com"
              bind:value={email}
              autocomplete="username"
              required
            />
          </div>

          <label for="password">Contraseña</label>
          <div class="input-container">
            <span class="input-icon">⌑</span>
            <input
              id="password"
              type="password"
              placeholder="Introduce tu contraseña"
              bind:value={password}
              autocomplete="current-password"
              required
            />
          </div>

          <button class="login-button" type="submit" disabled={ingresando}>
            {ingresando ? 'Verificando acceso...' : 'Acceder a la Intranet'}
            <span>→</span>
          </button>
        </form>

        <div class="security-note"><span>▣</span>Acceso privado y protegido</div>

        <div class="register-note">
          <strong>¿No tienes una cuenta?</strong>
          <p>
            El acceso es administrado exclusivamente por NEXBYTE STORE.
            Contacta al administrador para recibir tus credenciales.
          </p>
        </div>

        <a href="/" class="back-link">← Volver a la tienda</a>
      </div>
    </section>
  </main>
{:else}
  <!-- PANEL INTERNO DE EMPLEADOS -->
  <div class="dashboard">
    <header class="topbar">
      <a href="/" class="logo">NEXBYTE<span>STORE</span></a>

      <div class="topbar-right">
        <div class="account">
          <div class="avatar">{(perfil?.full_name || 'E').charAt(0).toUpperCase()}</div>
          <div>
            <strong>{perfil?.full_name || 'Empleado'}</strong>
            <small>Empleado autorizado</small>
          </div>
        </div>
        <button class="logout" onclick={cerrarSesion}>Cerrar sesión</button>
      </div>
    </header>

    <main class="dashboard-main">
      <section class="welcome">
        <div>
          <p class="dashboard-label">INTRANET / PANEL PRINCIPAL</p>
          <h1>Bienvenido, {perfil?.full_name || 'Empleado'}</h1>
          <p>
            Consulta y administra los movimientos de mercancía de NEXBYTE STORE
            desde tu espacio de trabajo.
          </p>
        </div>
        <div class="welcome-icon">N</div>
      </section>

      {#if error}
        <div class="alerta">{error}</div>
      {/if}

      {#if mensaje}
        <div class="mensaje-exito">✓ {mensaje}</div>
      {/if}

      <!-- ESTADÍSTICAS -->
      <section class="stats">
        <article class="stat-card">
          <div class="stat-icon orange">▦</div>
          <div>
            <span>Productos registrados</span>
            <strong>{productos.length}</strong>
          </div>
        </article>

        <article class="stat-card">
          <div class="stat-icon blue">▤</div>
          <div>
            <span>Unidades disponibles</span>
            <strong>{unidades}</strong>
          </div>
        </article>

        <article class="stat-card">
          <div class="stat-icon yellow">!</div>
          <div>
            <span>Existencias bajas</span>
            <strong>{productosBajos}</strong>
          </div>
        </article>

        <article class="stat-card">
          <div class="stat-icon red">×</div>
          <div>
            <span>Productos agotados</span>
            <strong>{productosAgotados}</strong>
          </div>
        </article>
      </section>

      <!-- GESTIÓN DE MERCANCÍA -->
      <section class="mercancia-section">
        <div class="mercancia-heading">
          <div>
            <span class="section-tag">CONTROL DE EXISTENCIAS</span>
            <h2>Gestión de mercancía</h2>
            <p>Registra entradas y salidas y descarga todo el inventario disponible.</p>
          </div>
          <div class="mercancia-icon">📦</div>
        </div>

        <div class="mercancia-actions">
          <button class="mercancia-action entrada" onclick={() => abrirFormulario('entrada')}>
            <span class="action-icon">＋</span>
            <span class="action-info">
              <strong>Registrar entrada</strong>
              <small>Añadir unidades al inventario</small>
            </span>
            <span class="action-arrow">›</span>
          </button>

          <button class="mercancia-action salida" onclick={() => abrirFormulario('salida')}>
            <span class="action-icon">－</span>
            <span class="action-info">
              <strong>Registrar salida</strong>
              <small>Descontar unidades del inventario</small>
            </span>
            <span class="action-arrow">›</span>
          </button>

          <button class="mercancia-action exportar" onclick={exportarInventario}>
            <span class="action-icon">⇩</span>
            <span class="action-info">
              <strong>Descargar inventario</strong>
              <small>Exportar todos los productos en CSV</small>
            </span>
            <span class="action-arrow">›</span>
          </button>
        </div>
      </section>

      <!-- FORMULARIO DE ENTRADA / SALIDA -->
      {#if mostrarFormulario}
        <div class="modal-overlay" onclick={(e) => {
          if (e.target === e.currentTarget && !guardandoMovimiento) mostrarFormulario = false;
        }}>
          <section class="mercancia-modal" role="dialog" aria-modal="true" aria-labelledby="modal-title">
            <div class="modal-header">
              <div>
                <span class="modal-tag">MOVIMIENTO DE INVENTARIO</span>
                <h2 id="modal-title">
                  {tipoMovimiento === 'entrada' ? 'Registrar entrada de mercancía' : 'Registrar salida de mercancía'}
                </h2>
                <p>Completa los datos del movimiento.</p>
              </div>
              <button
                class="modal-close"
                type="button"
                aria-label="Cerrar"
                disabled={guardandoMovimiento}
                onclick={() => mostrarFormulario = false}
              >×</button>
            </div>

            <form onsubmit={(e) => { e.preventDefault(); registrarMovimiento(); }}>
              <div class="form-group">
                <label for="productoMovimiento">Producto</label>
                <select id="productoMovimiento" bind:value={productoSeleccionado} required>
                  <option value="">Seleccionar producto</option>
                  {#each productos.filter((p) => p.is_active) as producto (producto.id)}
                    <option value={producto.id}>
                      {producto.name} — Stock: {producto.stock ?? 0}
                    </option>
                  {/each}
                </select>
              </div>

              <div class="form-group">
                <label for="cantidadMovimiento">Cantidad de unidades</label>
                <input
                  id="cantidadMovimiento"
                  type="number"
                  min="1"
                  step="1"
                  bind:value={cantidadMovimiento}
                  required
                />
              </div>

              <div class="form-group">
                <label for="notaMovimiento">Observación <span>(opcional)</span></label>
                <textarea
                  id="notaMovimiento"
                  rows="3"
                  bind:value={notaMovimiento}
                  placeholder="Escribe una observación sobre este movimiento..."
                ></textarea>
              </div>

              <div class:entrada-notice={tipoMovimiento === 'entrada'}
                   class:salida-notice={tipoMovimiento === 'salida'}
                   class="movement-notice">
                <strong>{tipoMovimiento === 'entrada' ? '＋' : '－'}</strong>
                <span>
                  {tipoMovimiento === 'entrada'
                    ? 'Las unidades se agregarán al inventario.'
                    : 'Las unidades se descontarán del inventario.'}
                </span>
              </div>

              <div class="modal-buttons">
                <button
                  type="button"
                  class="btn-cancelar"
                  disabled={guardandoMovimiento}
                  onclick={() => mostrarFormulario = false}
                >Cancelar</button>

                <button
                  type="submit"
                  class="btn-confirmar"
                  disabled={guardandoMovimiento || !productoSeleccionado}
                >
                  {guardandoMovimiento ? 'Procesando...' : 'Confirmar movimiento'}
                </button>
              </div>
            </form>
          </section>
        </div>
      {/if}

      <!-- INVENTARIO -->
      <section class="inventory">
        <div class="inventory-heading">
          <div>
            <h2>Inventario general</h2>
            <p>Consulta los productos y sus existencias actuales.</p>
          </div>
          <button class="refresh" onclick={cargarInventario}>↻ Actualizar inventario</button>
        </div>

        <div class="search-container">
          <span>⌕</span>
          <input
            type="search"
            placeholder="Buscar producto por nombre..."
            bind:value={busqueda}
          />
        </div>

        <div class="table-container">
          <table>
            <thead>
              <tr>
                <th>Producto</th>
                <th>Precio</th>
                <th>Existencias</th>
                <th>Disponibilidad</th>
              </tr>
            </thead>
            <tbody>
              {#each productosFiltrados as producto (producto.id)}
                <tr>
                  <td>
                    <div class="product-info">
                      <div class="product-placeholder">N</div>
                      <div>
                        <strong>{producto.name}</strong>
                        <small>{producto.description || 'Sin descripción'}</small>
                      </div>
                    </div>
                  </td>
                  <td>RD$ {Number(producto.price || 0).toLocaleString('es-DO')}</td>
                  <td><strong>{producto.stock ?? 0}</strong></td>
                  <td>
                    {#if !producto.is_active}
                      <span class="status inactive">Inactivo</span>
                    {:else if Number(producto.stock) === 0}
                      <span class="status exhausted">Agotado</span>
                    {:else if Number(producto.stock) <= 5}
                      <span class="status low">Stock bajo</span>
                    {:else}
                      <span class="status active">Disponible</span>
                    {/if}
                  </td>
                </tr>
              {:else}
                <tr><td colspan="4" class="no-results">No se encontraron productos.</td></tr>
              {/each}
            </tbody>
          </table>
        </div>
      </section>

      <div class="notice">
        <span>ⓘ</span>
        Los movimientos de mercancía actualizan las existencias del inventario.
        La creación y edición de productos continúa bajo la administración correspondiente.
      </div>

      <footer class="dashboard-footer">NEXBYTE STORE · INTRANET DE EMPLEADOS</footer>
    </main>
  </div>
{/if}

<style>
  :global(*) { box-sizing: border-box; }
  :global(body) {
    margin: 0;
    font-family: Arial, Helvetica, sans-serif;
    color: #20232b;
    background: #f5f6f8;
  }
  :global(button), :global(input), :global(select), :global(textarea) { font: inherit; }

  .logo {
    font-size: 23px;
    font-weight: 900;
    color: white;
    text-decoration: none;
    letter-spacing: -1px;
  }
  .logo span { color: #f47732; }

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
  .brand-content h1 span { color: #f47732; display: block; }
  .brand-description {
    color: #aeb4c0;
    line-height: 1.8;
    font-size: 15px;
    max-width: 450px;
  }
  .brand-footer { margin-top: 55px; font-size: 12px; color: #c3c7cf; }
  .online-dot {
    display: inline-block;
    width: 8px;
    height: 8px;
    background: #35c982;
    border-radius: 50%;
    margin-right: 8px;
  }
  .copyright { color: #858b96; font-size: 11px; position: relative; z-index: 1; }
  .login-side { display: grid; place-items: center; padding: 45px 25px; }
  .login-box { width: 100%; max-width: 420px; }
  .login-icon {
    width: 48px;
    height: 48px;
    background: #fff0e7;
    color: #f47732;
    display: grid;
    place-items: center;
    border-radius: 12px;
    font-size: 25px;
  }
  .login-label { margin-top: 30px; }
  .login-box h2 { font-size: 32px; margin: 10px 0; }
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
  .input-container { position: relative; }
  .input-icon { position: absolute; left: 15px; top: 14px; color: #9298a3; }
  .input-container input {
    width: 100%;
    padding: 14px 15px 14px 43px;
    border: 1px solid #e0e2e6;
    border-radius: 8px;
    outline: none;
    background: #fafafa;
    font-size: 14px;
  }
  .input-container input:focus { border-color: #f47732; background: white; }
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
  .login-button:hover { background: #df6425; }
  .login-button:disabled { opacity: .6; cursor: not-allowed; }
  .security-note {
    display: flex;
    justify-content: center;
    gap: 8px;
    color: #858b96;
    font-size: 12px;
    margin-top: 23px;
  }
  .security-note span { color: #249767; }
  .register-note {
    margin-top: 30px;
    padding: 18px;
    border-radius: 8px;
    background: #f6f7f9;
    font-size: 12px;
    line-height: 1.6;
  }
  .register-note p { color: #777e89; margin-bottom: 0; }
  .back-link {
    display: block;
    text-align: center;
    margin-top: 28px;
    color: #777e89;
    text-decoration: none;
    font-size: 13px;
  }
  .back-link:hover { color: #f47732; }

  /* MENSAJES Y CARGA */
  .alerta {
    background: #fff0ee;
    color: #b42318;
    border: 1px solid #ffd6d1;
    padding: 13px;
    border-radius: 7px;
    font-size: 13px;
    margin: 18px 0;
    line-height: 1.5;
  }
  .mensaje-exito {
    background: #eaf8ef;
    color: #187443;
    border: 1px solid #c8eed5;
    padding: 13px 15px;
    border-radius: 8px;
    font-size: 13px;
    margin: 0 0 20px;
  }
  .cargando {
    min-height: 100vh;
    display: flex;
    flex-direction: column;
    align-items: center;
    justify-content: center;
    color: #777;
    gap: 15px;
  }
  .spinner {
    width: 35px;
    height: 35px;
    border: 3px solid #eee;
    border-top-color: #f47732;
    border-radius: 50%;
    animation: girar .8s linear infinite;
  }
  @keyframes girar { to { transform: rotate(360deg); } }

  /* DASHBOARD */
  .dashboard { min-height: 100vh; background: #f5f6f8; }
  .topbar {
    background: #151922;
    padding: 18px 6%;
    display: flex;
    align-items: center;
    justify-content: space-between;
    color: white;
  }
  .topbar-right { display: flex; align-items: center; gap: 25px; }
  .account { display: flex; align-items: center; gap: 10px; }
  .account strong, .account small { display: block; }
  .account strong { font-size: 13px; }
  .account small { font-size: 11px; color: #aeb4c0; margin-top: 4px; }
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
  .logout:hover { background: #292f3a; }
  .dashboard-main { max-width: 1250px; margin: 0 auto; padding: 45px 25px; }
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
  .welcome h1 { font-size: 29px; margin: 12px 0; }
  .welcome p:last-child { color: #b9c0cb; font-size: 14px; line-height: 1.6; }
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
  .stats {
    display: grid;
    grid-template-columns: repeat(4, 1fr);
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
  }
  .stat-icon {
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
  .yellow { background: #fff4dc; color: #a56a13; }
  .red { background: #ffeded; color: #d94e4e; }
  .stat-card span, .stat-card strong { display: block; }
  .stat-card span { color: #858b96; font-size: 12px; }
  .stat-card strong { font-size: 27px; margin-top: 5px; }

  /* GESTIÓN DE MERCANCÍA */
  .mercancia-section {
    background: #fff;
    border: 1px solid #e8edf3;
    border-radius: 13px;
    padding: 25px;
    margin-bottom: 25px;
    box-shadow: 0 4px 18px #17203308;
  }
  .mercancia-heading {
    display: flex;
    justify-content: space-between;
    align-items: center;
    gap: 15px;
    margin-bottom: 22px;
  }
  .section-tag {
    color: #f47732;
    font-size: 10px;
    font-weight: 800;
    letter-spacing: 1.4px;
  }
  .mercancia-heading h2 { color: #202b3c; font-size: 21px; margin: 7px 0; }
  .mercancia-heading p { color: #858b96; font-size: 13px; margin: 0; }
  .mercancia-icon {
    width: 48px;
    height: 48px;
    display: grid;
    place-items: center;
    border-radius: 12px;
    background: #fff0e7;
    font-size: 23px;
    flex-shrink: 0;
  }
  .mercancia-actions {
    display: grid;
    grid-template-columns: repeat(3, minmax(0, 1fr));
    gap: 13px;
  }
  .mercancia-action {
    display: flex;
    align-items: center;
    gap: 12px;
    min-width: 0;
    padding: 16px;
    border: 1px solid #e8edf3;
    border-radius: 11px;
    background: white;
    text-align: left;
    cursor: pointer;
    transition: .2s ease;
  }
  .mercancia-action:hover {
    transform: translateY(-2px);
    border-color: #cbd5e1;
    box-shadow: 0 7px 18px #1720330d;
  }
  .action-icon {
    width: 42px;
    height: 42px;
    min-width: 42px;
    display: grid;
    place-items: center;
    border-radius: 10px;
    font-size: 23px;
    font-weight: bold;
  }
  .entrada .action-icon { background: #e9f9ef; color: #16a34a; }
  .salida .action-icon { background: #fff0ed; color: #e05252; }
  .exportar .action-icon { background: #eff4ff; color: #4775d8; }
  .action-info { display: flex; flex-direction: column; gap: 5px; flex: 1; min-width: 0; }
  .action-info strong { color: #263247; font-size: 12px; }
  .action-info small { color: #8994a5; font-size: 10px; line-height: 1.4; }
  .action-arrow { color: #a6afbd; font-size: 22px; }

  /* MODAL DE MOVIMIENTOS */
  .modal-overlay {
    position: fixed;
    inset: 0;
    z-index: 9999;
    display: flex;
    align-items: center;
    justify-content: center;
    padding: 20px;
    background: #0f172a99;
    backdrop-filter: blur(4px);
  }
  .mercancia-modal {
    width: 100%;
    max-width: 510px;
    max-height: 90vh;
    overflow-y: auto;
    padding: 27px;
    background: white;
    border-radius: 16px;
    box-shadow: 0 20px 60px #0003;
    animation: modalAppear .2s ease;
  }
  @keyframes modalAppear {
    from { opacity: 0; transform: translateY(10px); }
    to { opacity: 1; transform: translateY(0); }
  }
  .modal-header {
    display: flex;
    justify-content: space-between;
    gap: 15px;
    margin-bottom: 24px;
  }
  .modal-tag { color: #f47732; font-size: 9px; font-weight: 800; letter-spacing: 1.2px; }
  .modal-header h2 { color: #182235; font-size: 19px; margin: 8px 0 6px; }
  .modal-header p { color: #8792a3; font-size: 12px; margin: 0; }
  .modal-close {
    width: 34px;
    height: 34px;
    border: none;
    border-radius: 9px;
    background: #f1f3f6;
    color: #64748b;
    font-size: 23px;
    cursor: pointer;
    flex-shrink: 0;
  }
  .modal-close:hover { background: #e5e9ef; color: #172033; }
  .form-group { display: flex; flex-direction: column; gap: 8px; margin-bottom: 18px; }
  .form-group label { color: #344054; font-size: 12px; font-weight: 700; }
  .form-group label span { color: #9aa4b2; font-weight: 400; }
  .form-group input, .form-group select, .form-group textarea {
    width: 100%;
    box-sizing: border-box;
    border: 1px solid #dfe5ed;
    border-radius: 9px;
    padding: 12px 13px;
    color: #263247;
    background: white;
    outline: none;
    font-family: inherit;
    font-size: 13px;
    transition: border-color .2s, box-shadow .2s;
  }
  .form-group input:focus, .form-group select:focus, .form-group textarea:focus {
    border-color: #4775d8;
    box-shadow: 0 0 0 3px #4775d81a;
  }
  .form-group textarea { resize: vertical; min-height: 85px; }
  .movement-notice {
    display: flex;
    align-items: center;
    gap: 11px;
    padding: 12px;
    margin: 5px 0 22px;
    border-radius: 9px;
    font-size: 11px;
  }
  .movement-notice strong { font-size: 19px; }
  .entrada-notice { background: #edf9f1; color: #16803d; }
  .salida-notice { background: #fff1ef; color: #d64a42; }
  .modal-buttons { display: flex; justify-content: flex-end; gap: 10px; }
  .btn-cancelar, .btn-confirmar {
    border: none;
    border-radius: 9px;
    padding: 12px 17px;
    font-size: 12px;
    font-weight: 700;
    cursor: pointer;
    transition: .2s;
  }
  .btn-cancelar { background: #f0f2f5; color: #596579; }
  .btn-cancelar:hover { background: #e4e8ee; }
  .btn-confirmar { background: #f47732; color: white; }
  .btn-confirmar:hover { background: #df6425; }
  .btn-confirmar:disabled, .btn-cancelar:disabled, .modal-close:disabled {
    opacity: .55;
    cursor: not-allowed;
  }

  /* TABLA DE INVENTARIO */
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
  .inventory-heading h2 { font-size: 20px; margin: 0 0 7px; }
  .inventory-heading p { color: #858b96; font-size: 13px; margin: 0; }
  .refresh {
    border: 1px solid #e5e6e9;
    background: white;
    padding: 10px 15px;
    border-radius: 7px;
    cursor: pointer;
  }
  .refresh:hover { border-color: #f47732; color: #f47732; }
  .search-container {
    display: flex;
    align-items: center;
    gap: 10px;
    border: 1px solid #e0e2e6;
    border-radius: 8px;
    padding: 0 14px;
    max-width: 400px;
    margin-bottom: 20px;
    color: #858b96;
  }
  .search-container input {
    width: 100%;
    border: 0;
    outline: none;
    padding: 13px 0;
    background: transparent;
  }
  .table-container { overflow-x: auto; }
  table { width: 100%; border-collapse: collapse; min-width: 650px; }
  th, td { padding: 17px 12px; border-bottom: 1px solid #eee; text-align: left; }
  th { color: #858b96; font-size: 11px; text-transform: uppercase; }
  td { font-size: 13px; }
  .product-info { display: flex; align-items: center; gap: 12px; }
  .product-placeholder {
    width: 48px;
    height: 48px;
    display: grid;
    place-items: center;
    border-radius: 7px;
    background: #fff0e7;
    color: #f47732;
    font-size: 20px;
    font-weight: 900;
  }
  .product-info strong, .product-info small { display: block; }
  .product-info small { margin-top: 5px; color: #9298a3; max-width: 180px; }
  .status { padding: 6px 10px; border-radius: 20px; font-size: 11px; }
  .active { background: #e8f7ee; color: #16834b; }
  .low { background: #fff4dc; color: #a56a13; }
  .exhausted, .inactive { background: #fdebea; color: #b42318; }
  .no-results { text-align: center; color: #858b96; padding: 30px; }
  .notice {
    display: flex;
    gap: 10px;
    color: #777e89;
    font-size: 12px;
    line-height: 1.6;
    margin-top: 22px;
  }
  .notice span { color: #f47732; }
  .dashboard-footer { text-align: center; color: #9298a3; font-size: 11px; margin-top: 30px; }

  /* RESPONSIVE */
  @media (max-width: 1000px) {
    .stats { grid-template-columns: repeat(2, 1fr); }
    .mercancia-actions { grid-template-columns: 1fr; }
  }
  @media (max-width: 850px) {
    .login-page { grid-template-columns: 1fr; }
    .login-brand { min-height: 390px; padding: 30px; }
    .brand-content { margin: 55px 0 30px; }
    .login-side { padding: 45px 25px; }
  }
  @media (max-width: 600px) {
    .topbar { padding: 17px 20px; flex-wrap: wrap; gap: 18px; }
    .topbar-right { width: 100%; justify-content: space-between; gap: 10px; }
    .welcome { padding: 25px; }
    .welcome-icon { display: none; }
    .welcome h1 { font-size: 24px; }
    .inventory, .mercancia-section { padding: 18px; }
    .inventory-heading { align-items: flex-start; flex-direction: column; }
    .stats { grid-template-columns: 1fr; }
    .mercancia-heading { align-items: flex-start; }
    .mercancia-modal { padding: 21px; }
    .modal-header h2 { font-size: 16px; }
    .modal-buttons { flex-direction: column-reverse; }
    .modal-buttons button { width: 100%; }
  }
</style>
