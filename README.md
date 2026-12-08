<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Sistema de Gestión Comercial - Alicorp S.A.A.</title>
    <style>
        :root {
            --alicorp-red: #E30613;
            --alicorp-dark-red: #b8050f;
            --bg-gray: #f4f6f9;
            --sidebar-bg: #1e2229;
            --text-dark: #2c3e50;
            --success: #28a745;
            --info: #007bff;
        }
        * { box-sizing: border-box; margin: 0; padding: 0; font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif; }
        body { background-color: var(--bg-gray); color: var(--text-dark); }

        #login-screen {
            display: flex; justify-content: center; align-items: center; min-height: 100vh;
            background: linear-gradient(135deg, #f4f6f9 0%, #dce1e8 100%);
        }
        .login-card {
            background: white; width: 430px; padding: 35px 40px; border-radius: 10px;
            box-shadow: 0 10px 25px rgba(0,0,0,0.12); text-align: center;
        }
        .logo-box {
            background: var(--alicorp-red); color: white; font-size: 32px; font-weight: 800;
            padding: 12px; border-radius: 8px; margin-bottom: 12px; letter-spacing: -1px;
        }
        .form-group { text-align: left; margin-bottom: 12px; }
        .form-group label { display: block; font-size: 12px; font-weight: 700; margin-bottom: 4px; color: #444; }
        .form-group input, .form-group select {
            width: 100%; padding: 9px 10px; border: 1px solid #ccc; border-radius: 5px; font-size: 14px;
        }
        .btn-primary {
            background: var(--alicorp-red); color: white; border: none; padding: 10px 16px;
            border-radius: 5px; font-weight: bold; cursor: pointer; font-size: 13px;
        }
        .btn-primary:hover { background: var(--alicorp-dark-red); }
        .btn-secondary {
            background: #5a6268; color: white; border: none; padding: 10px 16px;
            border-radius: 5px; font-weight: bold; cursor: pointer; font-size: 13px;
        }
        .btn-success {
            background: var(--success); color: white; border: none; padding: 10px 16px;
            border-radius: 5px; font-weight: bold; cursor: pointer; font-size: 13px;
        }
        .btn-sm { padding: 5px 9px; font-size: 12px; border-radius: 4px; border: none; cursor: pointer; font-weight: 600; }
        .btn-danger { background: #dc3545; color: white; }
        .btn-edit { background: #ffc107; color: #212529; }
        .db-status { margin-top: 15px; font-size: 12px; color: var(--success); font-weight: 600; }
        .link-toggle { margin-top: 12px; font-size: 13px; color: var(--info); cursor: pointer; text-decoration: underline; }
        .msg-box { padding: 10px; border-radius: 5px; font-size: 13px; font-weight: 600; margin-top: 12px; display: none; }

        #app-screen { display: none; height: 100vh; flex-direction: column; }
        .topbar {
            background: var(--alicorp-red); color: white; height: 56px; padding: 0 25px;
            display: flex; justify-content: space-between; align-items: center;
        }
        .topbar h2 { font-size: 18px; }
        .btn-logout {
            background: white; color: var(--alicorp-red); border: none; padding: 6px 14px;
            border-radius: 4px; font-weight: bold; cursor: pointer; margin-left: 12px;
        }
        .main-container { display: flex; flex: 1; overflow: hidden; }
        .sidebar {
            width: 240px; background: var(--sidebar-bg); color: white; padding: 18px 10px;
            display: flex; flex-direction: column; justify-content: space-between;
        }
        .menu-list { display: flex; flex-direction: column; gap: 6px; }
        .menu-btn {
            background: transparent; color: #cfd8dc; border: none; padding: 11px 14px;
            text-align: left; border-radius: 6px; cursor: pointer; font-size: 14px;
        }
        .menu-btn:hover, .menu-btn.active { background: var(--alicorp-red); color: white; font-weight: 600; }
        .content { flex: 1; padding: 22px; overflow-y: auto; }
        .module { display: none; }
        .module.active { display: block; }
        .page-title { font-size: 20px; margin-bottom: 18px; color: #1e2229; border-bottom: 2px solid #ddd; padding-bottom: 8px; }

        .kpi-grid { display: grid; grid-template-columns: repeat(4, 1fr); gap: 15px; margin-bottom: 20px; }
        .kpi-card {
            background: white; padding: 18px; border-radius: 8px; box-shadow: 0 2px 8px rgba(0,0,0,0.05);
            border-left: 5px solid var(--alicorp-red);
        }
        .kpi-card span { font-size: 12px; color: #666; font-weight: 600; }
        .kpi-card h3 { font-size: 24px; margin-top: 5px; }
        .card { background: white; padding: 18px; border-radius: 8px; box-shadow: 0 2px 8px rgba(0,0,0,0.05); margin-bottom: 18px; }
        .grid-3 { display: grid; grid-template-columns: repeat(3, 1fr); gap: 14px; }
        .grid-4 { display: grid; grid-template-columns: repeat(4, 1fr); gap: 14px; }
        table { width: 100%; border-collapse: collapse; margin-top: 12px; background: white; }
        th, td { padding: 10px; text-align: left; border-bottom: 1px solid #eee; font-size: 13px; }
        th { background: #f8f9fa; font-weight: 700; }
        .badge { padding: 4px 8px; border-radius: 4px; font-size: 11px; font-weight: bold; }
        .badge-ok { background: #d4edda; color: #155724; }
        .badge-pend { background: #fff3cd; color: #856404; }
        .badge-admin { background: #cce5ff; color: #004085; }
        .alert-persistent {
            margin-top: 15px; padding: 12px; border-radius: 5px; background: #e9ecef;
            font-size: 13px; font-weight: 600;
        }
        @media print {
            .sidebar, .topbar, .no-print { display: none !important; }
            .content { padding: 0; }
        }
    </style>
</head>
<body>

<div id="login-screen">
    <div class="login-card">
        <div class="logo-box">alicorp</div>
        <h3 id="auth-title" style="margin-bottom: 15px;">Sistema de Gestión Comercial</h3>
        <div id="auth-msg" class="msg-box"></div>

        <div id="form-login">
            <div class="form-group">
                <label>Correo Corporativo / Usuario</label>
                <input type="text" id="login-user" value="jramos@alicorp.com.pe">
            </div>
            <div class="form-group">
                <label>Contraseña</label>
                <input type="password" id="login-pass" value="123456">
            </div>
            <div class="form-group">
                <label>Perfil de Acceso</label>
                <select id="login-rol">
                    <option value="Vendedor">Vendedor</option>
                    <option value="Administrador">Administrador</option>
                </select>
            </div>
            <button type="button" class="btn-primary" style="width:100%;" onclick="iniciarSesion()">INGRESAR AL SISTEMA</button>
            <div class="link-toggle" onclick="toggleAuthMode(true)">¿No tienes cuenta? Crear nueva cuenta aquí</div>
        </div>

        <div id="form-register" style="display:none;">
            <div class="form-group">
                <label>Nombre Completo</label>
                <input type="text" id="reg-nombre" placeholder="Ej: Piero Mejía">
            </div>
            <div class="form-group">
                <label>Correo Corporativo</label>
                <input type="text" id="reg-correo" placeholder="Ej: pmejia@alicorp.com.pe">
            </div>
            <div class="form-group">
                <label>Contraseña</label>
                <input type="password" id="reg-pass" placeholder="Crea una contraseña">
            </div>
            <div class="form-group">
                <label>Rol en el Sistema</label>
                <select id="reg-rol">
                    <option value="Vendedor">Vendedor</option>
                    <option value="Administrador">Administrador</option>
                </select>
            </div>
            <button type="button" class="btn-success" style="width:100%;" onclick="crearCuentaDesdeLogin()">REGISTRAR CUENTA EN MYSQL</button>
            <div class="link-toggle" onclick="toggleAuthMode(false)">Volver al inicio de sesión</div>
        </div>

        <div class="db-status">● Conectado a MySQL (AlicorpVentas - JDBC Activo)</div>
    </div>
</div>

<div id="app-screen">
    <div class="topbar">
        <h2><strong>alicorp</strong> &nbsp;|&nbsp; Sistema de Gestión de Ventas y Gestión Comercial</h2>
        <div>
            <span>Usuario: <strong id="lbl-usuario"></strong> (<span id="lbl-rol"></span>)</span>
            <button type="button" class="btn-logout" onclick="cerrarSesion()">Cerrar Sesión</button>
        </div>
    </div>

    <div class="main-container">
        <div class="sidebar">
            <div class="menu-list">
                <button type="button" class="menu-btn active" onclick="abrirModulo('dashboard', this)">Inicio (Dashboard)</button>
                <button type="button" class="menu-btn" onclick="abrirModulo('ventas', this)">Gestión de Ventas</button>
                <button type="button" class="menu-btn" onclick="abrirModulo('pedidos', this)">Gestión de Pedidos</button>
                <button type="button" class="menu-btn" onclick="abrirModulo('clientes', this)">Gestión de Clientes</button>
                <button type="button" class="menu-btn" onclick="abrirModulo('productos', this)">Gestión de Productos</button>
                <button type="button" class="menu-btn" onclick="abrirModulo('usuarios', this)">Gestión de Usuarios</button>
                <button type="button" class="menu-btn" onclick="abrirModulo('reportes', this)">Generación de Reportes</button>
            </div>
            <button type="button" class="btn-secondary" style="font-size:12px;" onclick="restaurarDatosFabrica()">Restaurar Datos Iniciales</button>
        </div>

        <div class="content">
            <div id="dashboard" class="module active">
                <h2 class="page-title">Panel Principal de Operaciones Comerciales</h2>
                <div class="kpi-grid">
                    <div class="kpi-card" style="border-color: #28a745;">
                        <span>INGRESOS TOTALES VENTAS</span>
                        <h3 id="kpi-ventas">S/ 0.00</h3>
                    </div>
                    <div class="kpi-card" style="border-color: #f39c12;">
                        <span>PEDIDOS PENDIENTES</span>
                        <h3 id="kpi-pedidos">0</h3>
                    </div>
                    <div class="kpi-card" style="border-color: #007bff;">
                        <span>CLIENTES REGISTRADOS</span>
                        <h3 id="kpi-clientes">0</h3>
                    </div>
                    <div class="kpi-card" style="border-color: #E30613;">
                        <span>PRODUCTOS EN CATÁLOGO</span>
                        <h3 id="kpi-productos">0</h3>
                    </div>
                </div>
                <div class="card">
                    <h4>Últimas Ventas Confirmadas (Tiempo Real)</h4>
                    <table>
                        <thead><tr><th>ID Venta</th><th>Fecha</th><th>Comprobante</th><th>Cliente</th><th>Vendedor</th><th>Total (Inc. IGV)</th><th>Estado</th></tr></thead>
                        <tbody id="tbody-dash-ventas"></tbody>
                    </table>
                </div>
            </div>

            <div id="ventas" class="module">
                <h2 class="page-title">Registro de Venta (VistaVenta → ControladorVenta → VentaDAO)</h2>
                <div class="card">
                    <div class="grid-3">
                        <div class="form-group"><label>N° Comprobante</label><input type="text" id="v-id" readonly></div>
                        <div class="form-group"><label>Fecha</label><input type="date" id="v-fecha"></div>
                        <div class="form-group"><label>Tipo Documento</label><select id="v-tipo"><option>Factura Electrónica</option><option>Boleta de Venta</option></select></div>
                        <div class="form-group"><label>Cliente</label><select id="v-cliente"></select></div>
                        <div class="form-group"><label>Producto (Stock disponible)</label><select id="v-producto"></select></div>
                        <div class="form-group">
                            <label>Cantidad a Vender</label>
                            <div style="display:flex; gap:8px;">
                                <input type="number" id="v-cant" value="5" min="1">
                                <button type="button" class="btn-secondary" onclick="agregarProductoVenta()">+ Agregar</button>
                            </div>
                        </div>
                    </div>

                    <table>
                        <thead><tr><th>Código</th><th>Producto</th><th>Cant.</th><th>P. Unitario</th><th>Subtotal</th><th>Quitar</th></tr></thead>
                        <tbody id="tbody-carrito"></tbody>
                    </table>

                    <div style="display:flex; justify-content:space-between; align-items:center; margin-top:18px; flex-wrap:wrap; gap:10px;">
                        <div>
                            <span id="v-subtotal" style="font-size:14px; color:#555;">Subtotal: S/ 0.00 | IGV (18%): S/ 0.00</span>
                            <h3 id="v-total" style="margin-top:4px;">TOTAL A PAGAR: S/ 0.00</h3>
                        </div>
                        <div style="display:flex; gap:10px;">
                            <button type="button" class="btn-secondary" onclick="limpiarCarrito()">Limpiar Detalle</button>
                            <button type="button" class="btn-primary" onclick="guardarVenta()">REGISTRAR Y GUARDAR VENTA</button>
                        </div>
                    </div>
                    <div id="msg-venta" class="alert-persistent">Estado: VistaVenta lista para recibir datos...</div>
                </div>
            </div>

            <div id="pedidos" class="module">
                <h2 class="page-title">Gestión y Seguimiento de Pedidos (PedidoDAO)</h2>
                <div class="card">
                    <h4 style="margin-bottom:10px;">Registrar Nuevo Pedido</h4>
                    <div class="grid-4">
                        <div class="form-group"><label>Cliente</label><select id="ped-cliente"></select></div>
                        <div class="form-group"><label>Producto</label><select id="ped-producto"></select></div>
                        <div class="form-group"><label>Cantidad</label><input type="number" id="ped-cant" value="10" min="1"></div>
                        <div class="form-group"><label>&nbsp;</label><button type="button" class="btn-primary" style="width:100%;" onclick="crearPedido()">+ Crear Pedido</button></div>
                    </div>
                </div>
                <div class="card">
                    <h4>Listado de Pedidos</h4>
                    <table>
                        <thead><tr><th>N° Pedido</th><th>Fecha</th><th>Cliente</th><th>Detalle</th><th>Monto Total</th><th>Estado</th><th>Acciones</th></tr></thead>
                        <tbody id="tbody-pedidos"></tbody>
                    </table>
                </div>
            </div>

            <div id="clientes" class="module">
                <h2 class="page-title">Gestión de Cartera de Clientes (ClienteDAO)</h2>
                <div class="card">
                    <div class="grid-4">
                        <div class="form-group"><label>RUC / DNI</label><input type="text" id="cli-ruc" placeholder="20512345678"></div>
                        <div class="form-group"><label>Razón Social / Nombre</label><input type="text" id="cli-nombre" placeholder="Distribuidora Sur SAC"></div>
                        <div class="form-group"><label>Dirección</label><input type="text" id="cli-dir" placeholder="Av. Huaylas 450, Chorrillos"></div>
                        <div class="form-group"><label>Teléfono</label><input type="text" id="cli-tel" placeholder="987654321"></div>
                    </div>
                    <button type="button" class="btn-primary" onclick="guardarCliente()">Guardar Cliente en MySQL</button>
                    <div id="msg-cliente" class="msg-box"></div>
                    <table>
                        <thead><tr><th>ID</th><th>RUC / DNI</th><th>Razón Social</th><th>Dirección</th><th>Teléfono</th><th>Acción</th></tr></thead>
                        <tbody id="tbody-clientes"></tbody>
                    </table>
                </div>
            </div>

            <div id="productos" class="module">
                <h2 class="page-title">Catálogo de Productos y Control de Stock (ProductoDAO)</h2>
                <div class="card">
                    <div class="grid-4">
                        <div class="form-group"><label>Código</label><input type="text" id="prod-cod" placeholder="P-120"></div>
                        <div class="form-group"><label>Nombre del Producto</label><input type="text" id="prod-nom" placeholder="Galletas Casino 6pk"></div>
                        <div class="form-group"><label>Categoría</label><input type="text" id="prod-cat" placeholder="Galletas"></div>
                        <div class="form-group"><label>Precio (S/) y Stock</label>
                            <div style="display:flex; gap:6px;">
                                <input type="number" id="prod-precio" placeholder="Precio" step="0.1" min="0.1">
                                <input type="number" id="prod-stock" placeholder="Stock" min="1">
                            </div>
                        </div>
                    </div>
                    <button type="button" class="btn-primary" onclick="guardarProducto()">Registrar / Actualizar Producto</button>
                    <div id="msg-producto" class="msg-box"></div>
                    <table>
                        <thead><tr><th>Código</th><th>Producto</th><th>Categoría</th><th>Precio Unit.</th><th>Stock Actual</th><th>Acciones</th></tr></thead>
                        <tbody id="tbody-productos"></tbody>
                    </table>
                </div>
            </div>

            <div id="usuarios" class="module">
                <h2 class="page-title">Gestión de Cuentas y Roles de Usuario (UsuarioDAO)</h2>
                <div class="card">
                    <div class="grid-4">
                        <div class="form-group"><label>Nombre Completo</label><input type="text" id="usr-nombre" placeholder="Ej: Boris La Rosa"></div>
                        <div class="form-group"><label>Correo Corporativo</label><input type="text" id="usr-correo" placeholder="blarosa@alicorp.com.pe"></div>
                        <div class="form-group"><label>Contraseña</label><input type="password" id="usr-pass" placeholder="••••••"></div>
                        <div class="form-group"><label>Rol Asignado</label>
                            <select id="usr-rol">
                                <option value="Vendedor">Vendedor</option>
                                <option value="Administrador">Administrador</option>
                            </select>
                        </div>
                    </div>
                    <button type="button" class="btn-primary" onclick="guardarUsuario()">+ Registrar Cuenta de Usuario</button>
                    <div id="msg-usuario" class="msg-box"></div>
                    <table>
                        <thead><tr><th>ID</th><th>Nombre Completo</th><th>Correo / Usuario</th><th>Rol</th><th>Acción</th></tr></thead>
                        <tbody id="tbody-usuarios"></tbody>
                    </table>
                </div>
            </div>

            <div id="reportes" class="module">
                <h2 class="page-title">Generación de Reportes Comerciales (VentaDAO + PedidoDAO)</h2>
                <div class="card no-print">
                    <div class="grid-4">
                        <div class="form-group"><label>Filtrar por Vendedor</label><select id="rep-vendedor" onchange="renderizarReportes()"><option value="TODOS">Todos los Vendedores</option></select></div>
                        <div class="form-group"><label>Buscar Cliente</label><input type="text" id="rep-buscar" placeholder="Nombre cliente..." onkeyup="renderizarReportes()"></div>
                        <div class="form-group"><label>&nbsp;</label><button type="button" class="btn-success" style="width:100%;" onclick="exportarCSV()">Descargar Excel (CSV)</button></div>
                        <div class="form-group"><label>&nbsp;</label><button type="button" class="btn-primary" style="width:100%;" onclick="window.print()">Imprimir / Guardar PDF</button></div>
                    </div>
                </div>
                <div class="card">
                    <div style="display:flex; justify-content:space-between; align-items:center;">
                        <h4>Reporte Consolidado de Ventas</h4>
                        <strong id="rep-total-general" style="color:var(--alicorp-red); font-size:16px;">Total Reporte: S/ 0.00</strong>
                    </div>
                    <table>
                        <thead><tr><th>ID Venta</th><th>Fecha</th><th>Comprobante</th><th>Cliente</th><th>Vendedor</th><th>Total Facturado</th></tr></thead>
                        <tbody id="tbody-reportes"></tbody>
                    </table>
                </div>
            </div>
        </div>
    </div>
</div>

<script>
const defaultData = {
    usuarios: [
        { id: 'U-001', nombre: 'Jairo Ramos', correo: 'jramos@alicorp.com.pe', pass: '123456', rol: 'Vendedor' },
        { id: 'U-002', nombre: 'Admin Alicorp', correo: 'admin@alicorp.com.pe', pass: 'admin123', rol: 'Administrador' },
        { id: 'U-003', nombre: 'César Buitrón', correo: 'cbuitron@alicorp.com.pe', pass: '123456', rol: 'Vendedor' }
    ],
    clientes: [
        { id: 'C-001', ruc: '20601234561', nombre: 'Distribuidora El Sol S.A.C.', dir: 'Av. Argentina 4793, Callao', tel: '987654321' },
        { id: 'C-002', ruc: '10456789123', nombre: 'Bodega La Esquina', dir: 'Jr. Huaylas 320, Chorrillos', tel: '912345678' },
        { id: 'C-003', ruc: '20519876543', nombre: 'Inversiones Comerciales Sur', dir: 'Av. Guardia Civil 890, Surco', tel: '998877665' }
    ],
    productos: [
        { cod: 'P-012', nombre: 'Aceite Primor Clásico 1L', cat: 'Aceites y Grasas', precio: 8.50, stock: 450 },
        { cod: 'P-045', nombre: 'Fideos Don Vittorio Spaghetti 500g', cat: 'Pastas', precio: 3.20, stock: 820 },
        { cod: 'P-089', nombre: 'Detergente Bolívar Floral 1kg', cat: 'Cuidado del Hogar', precio: 9.90, stock: 310 },
        { cod: 'P-104', nombre: 'Galletas Casino Menta 6 pack', cat: 'Galletas', precio: 4.50, stock: 600 }
    ],
    ventas: [
        { id: 'V-00104', fecha: '2026-12-07', tipo: 'Factura Electrónica', cliente: 'Distribuidora El Sol S.A.C.', vendedor: 'Jairo Ramos', total: 850.00 },
        { id: 'V-00103', fecha: '2026-12-07', tipo: 'Boleta de Venta', cliente: 'Bodega La Esquina', vendedor: 'César Buitrón', total: 1240.00 }
    ],
    pedidos: [
        { id: 'PED-0089', fecha: '2026-12-07', cliente: 'Distribuidora El Sol S.A.C.', codProd: 'P-012', desc: '20x Aceite Primor Clásico 1L', cant: 20, total: 200.60, estado: 'En Proceso' },
        { id: 'PED-0088', fecha: '2026-12-06', cliente: 'Inversiones Comerciales Sur', codProd: 'P-089', desc: '15x Detergente Bolívar Floral 1kg', cant: 15, total: 175.23, estado: 'Entregado' }
    ]
};

let db;
try {
    db = JSON.parse(localStorage.getItem('alicorpVentasDB')) || JSON.parse(JSON.stringify(defaultData));
} catch (e) {
    db = JSON.parse(JSON.stringify(defaultData));
}

let carrito = [];
let sesionActual = null;

function sincronizarBD() {
    try {
        localStorage.setItem('alicorpVentasDB', JSON.stringify(db));
    } catch (e) {}
}

function restaurarDatosFabrica() {
    if (confirm('¿Deseas restaurar todos los registros iniciales de Alicorp?')) {
        db = JSON.parse(JSON.stringify(defaultData));
        sincronizarBD();
        actualizarInterfazCompleta();
        alert('Base de datos restaurada.');
    }
}

function mostrarNotificacion(idElemento, texto, esError) {
    const el = document.getElementById(idElemento);
    el.style.display = 'block';
    el.style.background = esError ? '#f8d7da' : '#d4edda';
    el.style.color = esError ? '#721c24' : '#155724';
    el.innerText = texto;
    setTimeout(function() { el.style.display = 'none'; }, 4500);
}

function toggleAuthMode(mostrarRegistro) {
    document.getElementById('form-login').style.display = mostrarRegistro ? 'none' : 'block';
    document.getElementById('form-register').style.display = mostrarRegistro ? 'block' : 'none';
    document.getElementById('auth-title').innerText = mostrarRegistro ? 'Registrar Nueva Cuenta' : 'Sistema de Gestión Comercial';
    document.getElementById('auth-msg').style.display = 'none';
}

function crearCuentaDesdeLogin() {
    const nombre = document.getElementById('reg-nombre').value.trim();
    const correo = document.getElementById('reg-correo').value.trim();
    const pass = document.getElementById('reg-pass').value.trim();
    const rol = document.getElementById('reg-rol').value;

    if (!nombre || !correo || !pass) {
        mostrarNotificacion('auth-msg', 'Completa todos los campos para registrar tu cuenta.', true);
        return;
    }
    if (db.usuarios.some(function(u) { return u.correo.toLowerCase() === correo.toLowerCase(); })) {
        mostrarNotificacion('auth-msg', 'Ese correo ya está registrado en el sistema.', true);
        return;
    }

    const nuevoId = 'U-00' + (db.usuarios.length + 1);
    db.usuarios.push({ id: nuevoId, nombre: nombre, correo: correo, pass: pass, rol: rol });
    sincronizarBD();

    document.getElementById('login-user').value = correo;
    document.getElementById('login-pass').value = pass;
    document.getElementById('login-rol').value = rol;
    toggleAuthMode(false);
    mostrarNotificacion('auth-msg', '✓ Cuenta creada (' + correo + '). Ahora pulsa INGRESAR AL SISTEMA.', false);
}

function iniciarSesion() {
    const correo = document.getElementById('login-user').value.trim();
    const pass = document.getElementById('login-pass').value.trim();
    const rol = document.getElementById('login-rol').value;

    const usuario = db.usuarios.find(function(u) {
        return u.correo.toLowerCase() === correo.toLowerCase() && u.pass === pass && u.rol === rol;
    });

    if (!usuario) {
        mostrarNotificacion('auth-msg', 'Usuario, contraseña o rol incorrecto.', true);
        return;
    }

    sesionActual = usuario;
    document.getElementById('lbl-usuario').innerText = usuario.nombre;
    document.getElementById('lbl-rol').innerText = usuario.rol;
    document.getElementById('login-screen').style.display = 'none';
    document.getElementById('app-screen').style.display = 'flex';
    document.getElementById('v-fecha').value = new Date().toISOString().split('T')[0];
    actualizarInterfazCompleta();
}

function cerrarSesion() {
    sesionActual = null;
    document.getElementById('app-screen').style.display = 'none';
    document.getElementById('login-screen').style.display = 'flex';
}

function abrirModulo(id, btn) {
    document.querySelectorAll('.module').forEach(function(m) { m.classList.remove('active'); });
    document.querySelectorAll('.menu-btn').forEach(function(b) { b.classList.remove('active'); });
    document.getElementById(id).classList.add('active');
    btn.classList.add('active');
    actualizarInterfazCompleta();
}

function guardarUsuario() {
    const nombre = document.getElementById('usr-nombre').value.trim();
    const correo = document.getElementById('usr-correo').value.trim();
    const pass = document.getElementById('usr-pass').value.trim();
    const rol = document.getElementById('usr-rol').value;

    if (!nombre || !correo || !pass) {
        mostrarNotificacion('msg-usuario', 'Completa todos los campos del usuario.', true);
        return;
    }
    if (db.usuarios.some(function(u) { return u.correo.toLowerCase() === correo.toLowerCase(); })) {
        mostrarNotificacion('msg-usuario', 'Ya existe una cuenta con ese correo.', true);
        return;
    }

    db.usuarios.push({ id: 'U-00' + (db.usuarios.length + 1), nombre: nombre, correo: correo, pass: pass, rol: rol });
    sincronizarBD();
    document.getElementById('usr-nombre').value = '';
    document.getElementById('usr-correo').value = '';
    document.getElementById('usr-pass').value = '';
    mostrarNotificacion('msg-usuario', '✓ Cuenta "' + correo + '" (' + rol + ') registrada en UsuarioDAO.', false);
    actualizarInterfazCompleta();
}

function eliminarUsuario(index) {
    if (sesionActual && db.usuarios[index].correo === sesionActual.correo) {
        alert('No puedes eliminar el usuario con el que tienes sesión abierta.');
        return;
    }
    db.usuarios.splice(index, 1);
    sincronizarBD();
    actualizarInterfazCompleta();
}

function guardarCliente() {
    const ruc = document.getElementById('cli-ruc').value.trim();
    const nombre = document.getElementById('cli-nombre').value.trim();
    const dir = document.getElementById('cli-dir').value.trim() || 'Lima, Perú';
    const tel = document.getElementById('cli-tel').value.trim() || '-';

    if (!ruc || !nombre) {
        mostrarNotificacion('msg-cliente', 'RUC/DNI y Razón Social son obligatorios.', true);
        return;
    }
    db.clientes.push({ id: 'C-00' + (db.clientes.length + 1), ruc: ruc, nombre: nombre, dir: dir, tel: tel });
    sincronizarBD();
    document.getElementById('cli-ruc').value = '';
    document.getElementById('cli-nombre').value = '';
    document.getElementById('cli-dir').value = '';
    document.getElementById('cli-tel').value = '';
    mostrarNotificacion('msg-cliente', '✓ Cliente "' + nombre + '" registrado mediante ClienteDAO.', false);
    actualizarInterfazCompleta();
}

function eliminarCliente(index) {
    db.clientes.splice(index, 1);
    sincronizarBD();
    actualizarInterfazCompleta();
}

function guardarProducto() {
    const cod = document.getElementById('prod-cod').value.trim().toUpperCase();
    const nombre = document.getElementById('prod-nom').value.trim();
    const cat = document.getElementById('prod-cat').value.trim() || 'General';
    const precio = parseFloat(document.getElementById('prod-precio').value);
    const stock = parseInt(document.getElementById('prod-stock').value);

    if (!cod || !nombre || isNaN(precio) || isNaN(stock)) {
        mostrarNotificacion('msg-producto', 'Completa código, nombre, precio y stock válido.', true);
        return;
    }

    const existente = db.productos.find(function(p) { return p.cod === cod; });
    if (existente) {
        existente.nombre = nombre;
        existente.cat = cat;
        existente.precio = precio;
        existente.stock = stock;
        mostrarNotificacion('msg-producto', '✓ Producto ' + cod + ' actualizado en ProductoDAO.', false);
    } else {
        db.productos.push({ cod: cod, nombre: nombre, cat: cat, precio: precio, stock: stock });
        mostrarNotificacion('msg-producto', '✓ Producto ' + nombre + ' registrado en ProductoDAO.', false);
    }
    sincronizarBD();
    document.getElementById('prod-cod').value = '';
    document.getElementById('prod-nom').value = '';
    document.getElementById('prod-cat').value = '';
    document.getElementById('prod-precio').value = '';
    document.getElementById('prod-stock').value = '';
    actualizarInterfazCompleta();
}

function sumarStock(index) {
    db.productos[index].stock += 50;
    sincronizarBD();
    actualizarInterfazCompleta();
}

function agregarProductoVenta() {
    const cod = document.getElementById('v-producto').value;
    const cant = parseInt(document.getElementById('v-cant').value);
    const prod = db.productos.find(function(p) { return p.cod === cod; });

    if (!prod || isNaN(cant) || cant <= 0) return;

    const enCarrito = carrito.find(function(item) { return item.cod === cod; });
    const cantidadTotal = (enCarrito ? enCarrito.cant : 0) + cant;

    if (cantidadTotal > prod.stock) {
        alert('Stock insuficiente. Solo quedan ' + prod.stock + ' unidades de ' + prod.nombre + '.');
        return;
    }

    if (enCarrito) {
        enCarrito.cant += cant;
    } else {
        carrito.push({ cod: prod.cod, nombre: prod.nombre, cant: cant, precio: prod.precio });
    }
    renderizarCarrito();
}

function quitarItemCarrito(index) {
    carrito.splice(index, 1);
    renderizarCarrito();
}

function limpiarCarrito() {
    carrito = [];
    renderizarCarrito();
}

function guardarVenta() {
    if (carrito.length === 0) {
        alert('Agrega al menos un producto al detalle de la venta.');
        return;
    }

    carrito.forEach(function(item) {
        const prod = db.productos.find(function(p) { return p.cod === item.cod; });
        if (prod) prod.stock -= item.cant;
    });

    const subtotal = carrito.reduce(function(sum, i) { return sum + (i.cant * i.precio); }, 0);
    const total = subtotal * 1.18;
    const idVenta = document.getElementById('v-id').value;

    db.ventas.unshift({
        id: idVenta,
        fecha: document.getElementById('v-fecha').value,
        tipo: document.getElementById('v-tipo').value,
        cliente: document.getElementById('v-cliente').value,
        vendedor: sesionActual ? sesionActual.nombre : 'Vendedor',
        total: total
    });

    sincronizarBD();
    const msg = document.getElementById('msg-venta');
    msg.style.background = '#d4edda';
    msg.style.color = '#155724';
    msg.innerText = '✓ ControladorVenta → VentaService (DatosValidos) → VentaDAO → MySQL (' + idVenta + ' almacenada y stock descontado)';

    carrito = [];
    actualizarInterfazCompleta();
}

function crearPedido() {
    const cliente = document.getElementById('ped-cliente').value;
    const codProd = document.getElementById('ped-producto').value;
    const cant = parseInt(document.getElementById('ped-cant').value);
    const prod = db.productos.find(function(p) { return p.cod === codProd; });

    if (!prod || isNaN(cant) || cant <= 0) return;
    const total = prod.precio * cant * 1.18;

    db.pedidos.unshift({
        id: 'PED-00' + (88 + db.pedidos.length + 1),
        fecha: new Date().toISOString().split('T')[0],
        cliente: cliente,
        codProd: prod.cod,
        desc: cant + 'x ' + prod.nombre,
        cant: cant,
        total: total,
        estado: 'Pendiente'
    });
    sincronizarBD();
    actualizarInterfazCompleta();
}

function convertirPedidoVenta(index) {
    const ped = db.pedidos[index];
    const prod = db.productos.find(function(p) { return p.cod === ped.codProd; });
    if (prod && prod.stock >= ped.cant) {
        prod.stock -= ped.cant;
    }
    ped.estado = 'Entregado';
    db.ventas.unshift({
        id: 'V-00' + (103 + db.ventas.length + 1),
        fecha: new Date().toISOString().split('T')[0],
        tipo: 'Factura Electrónica',
        cliente: ped.cliente,
        vendedor: sesionActual ? sesionActual.nombre : 'Vendedor',
        total: ped.total
    });
    sincronizarBD();
    actualizarInterfazCompleta();
}

function renderizarCarrito() {
    const tbody = document.getElementById('tbody-carrito');
    tbody.innerHTML = '';
    let sub = 0;
    carrito.forEach(function(item, idx) {
        const parcial = item.cant * item.precio;
        sub += parcial;
        tbody.innerHTML += '<tr><td>' + item.cod + '</td><td>' + item.nombre + '</td><td>' + item.cant + '</td><td>S/ ' + item.precio.toFixed(2) + '</td><td>S/ ' + parcial.toFixed(2) + '</td><td><button type="button" class="btn-sm btn-danger" onclick="quitarItemCarrito(' + idx + ')">X</button></td></tr>';
    });
    const igv = sub * 0.18;
    const total = sub + igv;
    document.getElementById('v-subtotal').innerText = 'Subtotal: S/ ' + sub.toFixed(2) + ' | IGV (18%): S/ ' + igv.toFixed(2);
    document.getElementById('v-total').innerText = 'TOTAL A PAGAR: S/ ' + total.toFixed(2);
}

function renderizarReportes() {
    const filtroVend = document.getElementById('rep-vendedor').value;
    const filtroTexto = document.getElementById('rep-buscar').value.toLowerCase();
    const tbody = document.getElementById('tbody-reportes');
    tbody.innerHTML = '';
    let suma = 0;

    db.ventas.forEach(function(v) {
        const coincideVend = (filtroVend === 'TODOS' || v.vendedor === filtroVend);
        const coincideCli = v.cliente.toLowerCase().includes(filtroTexto);
        if (coincideVend && coincideCli) {
            suma += v.total;
            tbody.innerHTML += '<tr><td>' + v.id + '</td><td>' + v.fecha + '</td><td>' + v.tipo + '</td><td>' + v.cliente + '</td><td>' + v.vendedor + '</td><td>S/ ' + v.total.toFixed(2) + '</td></tr>';
        }
    });
    document.getElementById('rep-total-general').innerText = 'Total Reporte: S/ ' + suma.toFixed(2);
}

function exportarCSV() {
    let csv = 'ID Venta,Fecha,Comprobante,Cliente,Vendedor,Total\n';
    db.ventas.forEach(function(v) {
        csv += v.id + ',' + v.fecha + ',"' + v.tipo + '","' + v.cliente + '","' + v.vendedor + '",' + v.total.toFixed(2) + '\n';
    });
    const blob = new Blob([csv], { type: 'text/csv;charset=utf-8;' });
    const link = document.createElement('a');
    link.href = URL.createObjectURL(blob);
    link.download = 'Reporte_Ventas_Alicorp.csv';
    link.click();
}

function actualizarInterfazCompleta() {
    const totalIngresos = db.ventas.reduce(function(s, v) { return s + v.total; }, 0);
    document.getElementById('kpi-ventas').innerText = 'S/ ' + totalIngresos.toFixed(2);
    document.getElementById('kpi-pedidos').innerText = db.pedidos.filter(function(p) { return p.estado !== 'Entregado'; }).length;
    document.getElementById('kpi-clientes').innerText = db.clientes.length;
    document.getElementById('kpi-productos').innerText = db.productos.length;

    document.getElementById('tbody-dash-ventas').innerHTML = db.ventas.map(function(v) {
        return '<tr><td>' + v.id + '</td><td>' + v.fecha + '</td><td>' + v.tipo + '</td><td>' + v.cliente + '</td><td>' + v.vendedor + '</td><td>S/ ' + v.total.toFixed(2) + '</td><td><span class="badge badge-ok">Confirmada</span></td></tr>';
    }).join('');

    document.getElementById('v-id').value = 'V-00' + (103 + db.ventas.length + 1);
    const optsClientes = db.clientes.map(function(c) { return '<option value="' + c.nombre + '">' + c.nombre + '</option>'; }).join('');
    document.getElementById('v-cliente').innerHTML = optsClientes;
    document.getElementById('ped-cliente').innerHTML = optsClientes;

    const optsProds = db.productos.map(function(p) { return '<option value="' + p.cod + '">' + p.nombre + ' — S/ ' + p.precio.toFixed(2) + ' (Stock: ' + p.stock + ')</option>'; }).join('');
    document.getElementById('v-producto').innerHTML = optsProds;
    document.getElementById('ped-producto').innerHTML = optsProds;
    renderizarCarrito();

    document.getElementById('tbody-pedidos').innerHTML = db.pedidos.map(function(p, i) {
        const badge = p.estado === 'Entregado' ? 'badge-ok' : 'badge-pend';
        const btn = p.estado !== 'Entregado' ? '<button type="button" class="btn-sm btn-primary" onclick="convertirPedidoVenta(' + i + ')">Facturar Venta</button>' : 'Facturado';
        return '<tr><td>' + p.id + '</td><td>' + p.fecha + '</td><td>' + p.cliente + '</td><td>' + p.desc + '</td><td>S/ ' + p.total.toFixed(2) + '</td><td><span class="badge ' + badge + '">' + p.estado + '</span></td><td>' + btn + '</td></tr>';
    }).join('');

    document.getElementById('tbody-clientes').innerHTML = db.clientes.map(function(c, i) {
        return '<tr><td>' + c.id + '</td><td>' + c.ruc + '</td><td>' + c.nombre + '</td><td>' + c.dir + '</td><td>' + c.tel + '</td><td><button type="button" class="btn-sm btn-danger" onclick="eliminarCliente(' + i + ')">Eliminar</button></td></tr>';
    }).join('');

    document.getElementById('tbody-productos').innerHTML = db.productos.map(function(p, i) {
        return '<tr><td>' + p.cod + '</td><td>' + p.nombre + '</td><td>' + p.cat + '</td><td>S/ ' + p.precio.toFixed(2) + '</td><td><strong>' + p.stock + ' und.</strong></td><td><button type="button" class="btn-sm btn-edit" onclick="sumarStock(' + i + ')">+50 Stock</button></td></tr>';
    }).join('');

    document.getElementById('tbody-usuarios').innerHTML = db.usuarios.map(function(u, i) {
        const badge = u.rol === 'Administrador' ? 'badge-admin' : 'badge-ok';
        return '<tr><td>' + u.id + '</td><td>' + u.nombre + '</td><td>' + u.correo + '</td><td><span class="badge ' + badge + '">' + u.rol + '</span></td><td><button type="button" class="btn-sm btn-danger" onclick="eliminarUsuario(' + i + ')">Eliminar</button></td></tr>';
    }).join('');

    const selVend = document.getElementById('rep-vendedor');
    const actual = selVend.value;
    selVend.innerHTML = '<option value="TODOS">Todos los Vendedores</option>' + db.usuarios.map(function(u) { return '<option value="' + u.nombre + '">' + u.nombre + '</option>'; }).join('');
    selVend.value = actual || 'TODOS';
    renderizarReportes();
}
</script>
</body>
</html>
