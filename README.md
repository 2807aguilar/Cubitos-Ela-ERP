<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Cubitos Ela · Portal de Pedidos y Socios</title>
    <!-- Tailwind CSS -->
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- Fuente Inter -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&display=swap" rel="stylesheet">
    <script>
        tailwind.config = {
            theme: {
                extend: {
                    fontFamily: {
                        sans: ['Inter', 'sans-serif'],
                    },
                    colors: {
                        glacier: {
                            50: '#f0f9ff',
                            100: '#e0f2fe',
                            200: '#bae6fd',
                            300: '#7dd3fc',
                            400: '#38bdf8',
                            500: '#0ea5e9',
                            600: '#0284c7',
                            700: '#0369a1',
                            800: '#075985',
                            900: '#0c4a6e',
                        }
                    }
                }
            }
        }
    </script>
    <style>
        body {
            background: linear-gradient(135deg, #e0f2fe 0%, #f0f9ff 45%, #f8fafc 100%);
            min-height: 100vh;
        }
        .animate-fade-in {
            animation: fadeIn 0.3s ease-out forwards;
        }
        @keyframes fadeIn {
            from { opacity: 0; transform: translateY(6px); }
            to { opacity: 1; transform: translateY(0); }
        }
        /* Ocultar flechas nativas de inputs numéricos */
        input[type=number]::-webkit-inner-spin-button,
        input[type=number]::-webkit-outer-spin-button {
            -webkit-appearance: none;
            margin: 0;
        }
        input[type=number] {
            -moz-appearance: textfield;
        }
    </style>
</head>
<body class="font-sans text-slate-800 antialiased py-6 px-3 sm:px-6">

    <!-- Contenedor principal -->
    <main class="max-w-2xl mx-auto">

        <!-- Tarjeta principal -->
        <div class="bg-white/95 backdrop-blur-md rounded-3xl shadow-xl shadow-glacier-900/10 border border-glacier-100 overflow-hidden">

            <!-- Encabezado con branding Cubitos Ela -->
            <header class="bg-gradient-to-br from-glacier-900 via-glacier-800 to-glacier-600 text-white px-6 py-7 sm:px-8 sm:py-8 text-center relative overflow-hidden">
                <!-- Decoración sutil -->
                <div class="absolute -top-10 -right-10 w-36 h-36 rounded-full bg-white/10 blur-2xl"></div>
                <div class="absolute -bottom-10 -left-10 w-32 h-32 rounded-full bg-cyan-300/20 blur-2xl"></div>

                <!-- Logo SVG: Cubo de hielo + Gota de agua -->
                <div class="relative mx-auto w-16 h-16 rounded-2xl bg-white/15 backdrop-blur-sm border border-white/25 flex items-center justify-center shadow-lg mb-3">
                    <svg class="w-10 h-10 text-cyan-200" viewBox="0 0 64 64" fill="none" xmlns="http://www.w3.org/2000/svg">
                        <rect x="10" y="16" width="32" height="32" rx="7" fill="currentColor" fill-opacity="0.25" stroke="white" stroke-width="3"/>
                        <path d="M18 24H30" stroke="white" stroke-width="2.5" stroke-linecap="round"/>
                        <path d="M46 24C46 24 54 34.2 54 40C54 44.4183 50.4183 48 46 48C41.5817 48 38 44.4183 38 40C38 34.2 46 24 46 24Z" fill="#38bdf8" stroke="white" stroke-width="2.5"/>
                    </svg>
                </div>

                <h1 class="relative text-2xl sm:text-3xl font-extrabold tracking-tight">Cubitos Ela</h1>
                <p class="relative text-glacier-100 text-xs sm:text-sm font-medium mt-1">
                    Hielo en Cubitos &amp; Agua Purificada Ela · San Juan Pueblo, Atlántida
                </p>

                <!-- Badge de WhatsApp -->
                <div class="relative mt-4 inline-flex items-center gap-2 rounded-full bg-white/15 border border-white/25 px-4 py-1.5 text-xs font-semibold text-white">
                    <span class="w-2 h-2 rounded-full bg-emerald-400 animate-pulse"></span>
                    Pedidos directos por WhatsApp · 9377-1412
                </div>
            </header>

            <!-- Alerta de validación (sin usar alert()) -->
            <div id="formAlert" class="hidden mx-5 sm:mx-8 mt-5 rounded-2xl border border-rose-200 bg-rose-50 px-4 py-3 text-sm text-rose-800 flex items-start gap-2.5">
                <span class="text-base leading-none">⚠️</span>
                <span id="formAlertText" class="font-medium"></span>
            </div>

            <!-- Formulario de Pedido -->
            <form id="orderForm" class="p-5 sm:p-8 space-y-7" novalidate>

                <!-- 1. Modalidad de entrega -->
                <section class="space-y-3">
                    <h2 class="text-sm font-extrabold uppercase tracking-wider text-glacier-900 flex items-center gap-2">
                        <span class="w-6 h-6 rounded-lg bg-glacier-100 text-glacier-700 flex items-center justify-center text-xs font-bold">1</span>
                        ¿Cómo deseas recibir tu pedido?
                    </h2>
                    <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
                        <button type="button" data-delivery="Entrega a Domicilio / Ruta" class="delivery-btn rounded-2xl border-2 border-glacier-600 bg-glacier-50 px-4 py-3.5 text-left transition">
                            <p class="text-sm font-bold text-glacier-900">🚚 Entrega a Domicilio / Ruta</p>
                            <p class="text-xs text-slate-600 mt-0.5">Te lo llevamos hasta tu casa o negocio</p>
                        </button>
                        <button type="button" data-delivery="Recoger en Planta" class="delivery-btn rounded-2xl border-2 border-slate-200 bg-white px-4 py-3.5 text-left hover:border-glacier-300 transition">
                            <p class="text-sm font-bold text-glacier-900">🏭 Recoger en Planta</p>
                            <p class="text-xs text-slate-600 mt-0.5">San Juan Pueblo, Atlántida</p>
                        </button>
                    </div>
                </section>

                <!-- 2. Tipo de cliente -->
                <section class="space-y-3">
                    <h2 class="text-sm font-extrabold uppercase tracking-wider text-glacier-900 flex items-center gap-2">
                        <span class="w-6 h-6 rounded-lg bg-glacier-100 text-glacier-700 flex items-center justify-center text-xs font-bold">2</span>
                        Tipo de Cliente
                    </h2>
                    <div class="grid grid-cols-2 gap-3">
                        <button type="button" data-usertype="Cliente Final" class="user-type-btn rounded-2xl border-2 border-glacier-600 bg-glacier-50 px-4 py-3 text-center transition">
                            <p class="text-sm font-bold text-glacier-900">👤 Cliente Final</p>
                            <p class="text-[11px] text-slate-500">Precio detalle</p>
                        </button>
                        <button type="button" data-usertype="Socio / Mayorista" class="user-type-btn rounded-2xl border-2 border-slate-200 bg-white px-4 py-3 text-center hover:border-glacier-300 transition">
                            <p class="text-sm font-bold text-glacier-900">🤝 Socio / Mayorista</p>
                            <p class="text-[11px] text-slate-500">Pulpería, bar o evento</p>
                        </button>
                    </div>
                    <div id="clientNameWrapper" class="pt-1">
                        <label for="clientName" class="block text-xs font-semibold text-slate-700 mb-1">Tu nombre (opcional)</label>
                        <input type="text" id="clientName" placeholder="Ej: Carlos López" class="w-full rounded-xl border border-slate-200 bg-slate-50/70 px-3.5 py-2.5 text-sm focus:bg-white focus:border-glacier-500 focus:outline-none focus:ring-2 focus:ring-glacier-100 transition">
                    </div>

                    <!-- Tarjeta bloqueada cuando el cliente entra con su enlace personal (?socio=...) -->
                    <div id="lockedPartnerCard" class="hidden rounded-2xl border-2 border-emerald-500 bg-emerald-50 px-4 py-3 text-center">
                        <p class="text-[11px] font-bold uppercase tracking-wider text-emerald-700">Cuenta de Socio Verificada</p>
                        <p id="lockedPartnerName" class="text-lg font-extrabold text-emerald-950 mt-0.5"></p>
                    </div>
                </section>

                <!-- 3. Elige tus productos -->
                <section class="space-y-4">
                    <h2 class="text-sm font-extrabold uppercase tracking-wider text-glacier-900 flex items-center gap-2">
                        <span class="w-6 h-6 rounded-lg bg-glacier-100 text-glacier-700 flex items-center justify-center text-xs font-bold">3</span>
                        Elige tus Productos
                    </h2>

                    <!-- Banner de tarifa automática -->
                    <div id="wholesaleBanner" class="rounded-xl bg-glacier-50 border border-glacier-200 px-3.5 py-2.5 text-xs text-glacier-900/90 flex items-center gap-2 transition">
                        <span>💡</span>
                        <span><strong>Descuento automático:</strong> Al pedir <strong>6 bolsas de hielo o más</strong>, el precio baja solo de <strong>L 28 a L 23</strong> por bolsa.</span>
                    </div>

                    <div class="space-y-3">
                        <!-- Producto 1: Hielo en Cubitos (5 lb) -->
                        <div class="rounded-2xl border border-slate-200 bg-white p-4 flex flex-col sm:flex-row sm:items-center justify-between gap-4 shadow-sm hover:border-glacier-300 transition">
                            <div class="flex items-start gap-3">
                                <div class="w-12 h-12 rounded-2xl bg-glacier-50 border border-glacier-100 flex items-center justify-center text-2xl shrink-0">
                                    🧊
                                </div>
                                <div>
                                    <h3 class="text-sm sm:text-base font-bold text-glacier-900">Hielo en Cubitos · Bolsa 5 lb</h3>
                                    <p class="text-xs text-slate-500">Hielo cristalino y puro para tu negocio o evento</p>
                                    <p id="icePriceBadge" class="text-[11px] font-bold text-glacier-700 mt-1">Precio actual: L 28.00 c/u</p>
                                </div>
                            </div>
                            <div class="flex items-center justify-end gap-2 shrink-0">
                                <button type="button" data-item="ice" data-delta="-1" class="qty-btn w-10 h-10 rounded-xl bg-slate-100 hover:bg-slate-200 text-slate-700 font-extrabold text-lg flex items-center justify-center transition active:scale-95">−</button>
                                <input type="number" id="qtyIce" value="0" min="0" class="w-14 h-10 rounded-xl border border-slate-200 text-center font-bold text-glacier-900 text-base focus:border-glacier-500 focus:outline-none focus:ring-2 focus:ring-glacier-100">
                                <button type="button" data-item="ice" data-delta="1" class="qty-btn w-10 h-10 rounded-xl bg-glacier-600 hover:bg-glacier-700 text-white font-extrabold text-lg flex items-center justify-center shadow-sm transition active:scale-95">+</button>
                            </div>
                        </div>

                        <!-- Producto 2: Agua Purificada Ela (Galón / Garrafón) -->
                        <div class="rounded-2xl border border-slate-200 bg-white p-4 flex flex-col sm:flex-row sm:items-center justify-between gap-4 shadow-sm hover:border-glacier-300 transition">
                            <div class="flex items-start gap-3">
                                <div class="w-12 h-12 rounded-2xl bg-cyan-50 border border-cyan-100 flex items-center justify-center text-2xl shrink-0">
                                    💧
                                </div>
                                <div>
                                    <h3 class="text-sm sm:text-base font-bold text-glacier-900">Agua Purificada Ela · Galón / Garrafón</h3>
                                    <p class="text-xs text-slate-500">Agua purificada de la más alta calidad</p>
                                    <p class="text-[11px] font-bold text-cyan-700 mt-1">Precio: L 25.00 c/u</p>
                                </div>
                            </div>
                            <div class="flex items-center justify-end gap-2 shrink-0">
                                <button type="button" data-item="water" data-delta="-1" class="qty-btn w-10 h-10 rounded-xl bg-slate-100 hover:bg-slate-200 text-slate-700 font-extrabold text-lg flex items-center justify-center transition active:scale-95">−</button>
                                <input type="number" id="qtyWater" value="0" min="0" class="w-14 h-10 rounded-xl border border-slate-200 text-center font-bold text-glacier-900 text-base focus:border-glacier-500 focus:outline-none focus:ring-2 focus:ring-glacier-100">
                                <button type="button" data-item="water" data-delta="1" class="qty-btn w-10 h-10 rounded-xl bg-cyan-600 hover:bg-cyan-700 text-white font-extrabold text-lg flex items-center justify-center shadow-sm transition active:scale-95">+</button>
                            </div>
                        </div>
                    </div>

                    <!-- Resumen de total estimado -->
                    <div class="rounded-2xl bg-gradient-to-r from-glacier-900 to-glacier-800 text-white px-5 py-4 flex items-center justify-between shadow-md">
                        <div>
                            <p class="text-[11px] uppercase tracking-wider text-glacier-200 font-semibold">Total estimado</p>
                            <p id="totalBagsCount" class="text-xs text-glacier-100 mt-0.5">0 artículos</p>
                        </div>
                        <p id="estimatedTotal" class="text-2xl font-extrabold tracking-tight">L 0.00</p>
                    </div>
                </section>

                <!-- 4. Datos del cliente y entrega -->
                <section class="space-y-4">
                    <h2 class="text-sm font-extrabold uppercase tracking-wider text-glacier-900 flex items-center gap-2">
                        <span class="w-6 h-6 rounded-lg bg-glacier-100 text-glacier-700 flex items-center justify-center text-xs font-bold">4</span>
                        Datos de Contacto y Entrega
                    </h2>

                    <div>
                        <label for="phone" class="block text-xs font-semibold text-slate-700 mb-1">Número de celular / WhatsApp <span class="text-rose-500">*</span></label>
                        <input type="tel" id="phone" placeholder="Ej: 9377-1412" required class="w-full rounded-xl border border-slate-200 bg-slate-50/70 px-3.5 py-2.5 text-sm focus:bg-white focus:border-glacier-500 focus:outline-none focus:ring-2 focus:ring-glacier-100 transition">
                    </div>

                    <div id="businessNameWrapper" class="hidden space-y-3">
                        <div id="customBusinessInputWrapper">
                            <label for="businessName" class="block text-xs font-semibold text-slate-700 mb-1">Nombre de tu negocio / pulpería (opcional)</label>
                            <input type="text" id="businessName" placeholder="Ej: Pulpería La Bendición" class="w-full rounded-xl border border-slate-200 bg-slate-50/70 px-3.5 py-2.5 text-sm focus:bg-white focus:border-glacier-500 focus:outline-none focus:ring-2 focus:ring-glacier-100 transition">
                        </div>
                    </div>

                    <div id="addressWrapper">
                        <label for="address" class="block text-xs font-semibold text-slate-700 mb-1">Dirección o punto de referencia (opcional)</label>
                        <input type="text" id="address" placeholder="Ej: Barrio El Centro, frente al parque..." class="w-full rounded-xl border border-slate-200 bg-slate-50/70 px-3.5 py-2.5 text-sm focus:bg-white focus:border-glacier-500 focus:outline-none focus:ring-2 focus:ring-glacier-100 transition">
                    </div>

                    <div>
                        <label for="orderNotes" class="block text-xs font-semibold text-slate-700 mb-1">Notas adicionales (opcional)</label>
                        <textarea id="orderNotes" rows="3" maxlength="400" placeholder="Ej: Cantidad de bolsas y cantidad de tambos..." class="w-full rounded-xl border border-slate-200 bg-slate-50/70 px-3.5 py-2.5 text-sm focus:bg-white focus:border-glacier-500 focus:outline-none focus:ring-2 focus:ring-glacier-100 transition resize-none"></textarea>
                        <div class="text-right text-[11px] text-slate-400 mt-1" id="charCounter">0 / 400</div>
                    </div>
                </section>

                <!-- 5. Método de pago -->
                <section class="space-y-3">
                    <h2 class="text-sm font-extrabold uppercase tracking-wider text-glacier-900 flex items-center gap-2">
                        <span class="w-6 h-6 rounded-lg bg-glacier-100 text-glacier-700 flex items-center justify-center text-xs font-bold">5</span>
                        Método de Pago
                    </h2>
                    <div class="grid grid-cols-1 sm:grid-cols-2 gap-2.5">
                        <label class="cursor-pointer">
                            <input type="radio" name="payMethod" value="Efectivo contra entrega" class="peer sr-only" checked>
                            <div class="h-full rounded-2xl border border-slate-200 bg-white px-3.5 py-3 text-center text-xs sm:text-sm font-medium text-slate-700 peer-checked:border-glacier-600 peer-checked:bg-glacier-50 peer-checked:text-glacier-900 peer-checked:font-semibold transition">
                                💵 Efectivo
                            </div>
                        </label>
                        <label class="cursor-pointer">
                            <input type="radio" name="payMethod" value="Transferencia bancaria" class="peer sr-only">
                            <div class="h-full rounded-2xl border border-slate-200 bg-white px-3.5 py-3 text-center text-xs sm:text-sm font-medium text-slate-700 peer-checked:border-glacier-600 peer-checked:bg-glacier-50 peer-checked:text-glacier-900 peer-checked:font-semibold transition">
                                🏦 Transferencia BAC
                            </div>
                        </label>
                    </div>

                    <!-- Datos bancarios BAC Credomatic -->
                    <div id="bankDetailsBox" class="hidden rounded-2xl border border-rose-200 bg-rose-50/70 p-4 space-y-2.5 animate-fade-in">
                        <div class="flex items-center justify-between gap-2">
                            <span class="text-xs font-extrabold uppercase tracking-wider text-rose-700">🏦 Datos para Transferencia · BAC Credomatic</span>
                            <button type="button" id="copyAccountBtn" class="text-xs font-bold bg-rose-600 hover:bg-rose-700 text-white px-3 py-1 rounded-lg transition">
                                Copiar cuenta
                            </button>
                        </div>
                        <div class="text-xs sm:text-sm text-slate-700 space-y-1">
                            <p><strong>Banco:</strong> BAC Credomatic Honduras</p>
                            <p><strong>Cuenta:</strong> <span id="bacAccountNumber" class="font-mono font-bold text-slate-900">7400-0000-0000</span> <span class="text-[11px] text-slate-500">(cámbiala por tu número real)</span></p>
                            <p><strong>Titular:</strong> Cubitos Ela / Agua Purificada Ela</p>
                            <p class="text-[11px] text-slate-500 pt-1">Envía el comprobante junto con tu pedido por WhatsApp para validar el abono y despachar tu ticket.</p>
                        </div>
                        <p id="copyFeedback" class="hidden text-xs font-semibold text-emerald-700">✅ ¡Número de cuenta copiado!</p>
                    </div>
                </section>

                <!-- Botón de envío -->
                <button type="submit" class="w-full rounded-2xl bg-gradient-to-r from-emerald-600 to-emerald-500 hover:from-emerald-700 hover:to-emerald-600 text-white font-extrabold text-base py-4 shadow-lg shadow-emerald-600/25 flex items-center justify-center gap-2.5 active:scale-[0.99] transition">
                    <span>Enviar por WhatsApp</span>
                    <svg class="w-5 h-5" fill="currentColor" viewBox="0 0 24 24">
                        <path d="M20.52 3.48A11.86 11.86 0 0 0 12.06 0C5.46 0 .1 5.36.1 11.96c0 2.11.55 4.17 1.6 5.99L0 24l6.24-1.64a11.92 11.92 0 0 0 5.82 1.49h.01c6.6 0 11.96-5.36 11.96-11.96 0-3.19-1.24-6.19-3.51-8.41ZM12.07 21.8h-.01a9.86 9.86 0 0 1-5.03-1.38l-.36-.21-3.7.97.99-3.61-.24-.37a9.85 9.85 0 0 1-1.51-5.24c0-5.45 4.44-9.89 9.9-9.89 2.64 0 5.13 1.03 7 2.9a9.83 9.83 0 0 1 2.89 7c0 5.45-4.44 9.83-9.93 9.83Zm5.43-7.41c-.3-.15-1.76-.87-2.03-.97-.27-.1-.47-.15-.67.15-.2.3-.77.97-.94 1.16-.17.2-.35.22-.64.07-.3-.15-1.26-.46-2.39-1.48-.88-.79-1.48-1.76-1.65-2.06-.17-.3-.02-.46.13-.6.13-.13.3-.35.45-.52.15-.17.2-.3.3-.5.1-.2.05-.37-.02-.52-.08-.15-.67-1.61-.92-2.21-.24-.58-.49-.5-.67-.51h-.57c-.2 0-.52.07-.79.37-.27.3-1.04 1.02-1.04 2.48s1.07 2.88 1.21 3.08c.15.2 2.1 3.21 5.08 4.5.71.31 1.26.49 1.69.63.71.23 1.36.2 1.87.12.57-.08 1.76-.72 2.01-1.41.25-.7.25-1.29.17-1.41-.07-.12-.27-.2-.57-.35Z"/>
                    </svg>
                </button>
            </form>

            <!-- Pantalla de confirmación / Ticket -->
            <section id="confirmationView" class="hidden p-6 sm:p-10 text-center animate-fade-in">
                <div class="mx-auto w-16 h-16 rounded-full bg-emerald-100 text-emerald-600 flex items-center justify-center mb-4">
                    <svg class="w-9 h-9" fill="none" stroke="currentColor" stroke-width="2.5" viewBox="0 0 24 24">
                        <path stroke-linecap="round" stroke-linejoin="round" d="M5 13l4 4L19 7"/>
                    </svg>
                </div>
                <h2 class="text-2xl font-extrabold text-glacier-900">¡Ticket de Pedido Generado!</h2>
                <p class="text-sm text-slate-600 mt-1.5">
                    Abrimos WhatsApp con tu ticket detallado. Si no se abrió automáticamente, toca el botón verde de abajo.
                </p>

                <!-- Ticket visual estilo comprobante -->
                <div id="summaryBox" class="mt-6 text-left rounded-2xl border-2 border-dashed border-slate-300 bg-slate-50 p-5 space-y-2.5 text-sm font-mono"></div>

                <div class="mt-7 flex flex-col sm:flex-row gap-3 justify-center">
                    <a id="confirmWaLink" href="#" target="_blank" rel="noopener noreferrer" class="rounded-2xl bg-emerald-600 hover:bg-emerald-700 text-white font-bold text-sm px-6 py-3.5 shadow-md transition">
                        Abrir WhatsApp Ahora
                    </a>
                    <button type="button" id="newOrderBtn" class="rounded-2xl bg-glacier-100 hover:bg-glacier-200 text-glacier-900 font-bold text-sm px-6 py-3.5 transition">
                        Hacer otro pedido
                    </button>
                </div>
            </section>
        </div>

        <footer class="text-center text-xs text-slate-500 mt-5">
            © 2027 Cubitos Ela &amp; Agua Purificada Ela · San Juan Pueblo, Atlántida
        </footer>
    </main>

    <script>
        (function () {
            const PRICES = {
                iceDetail: 28,
                iceWholesale: 23,
                water: 25
            };

            const MIN_WHOLESALE_BAGS = 6;

            // Base de datos de precios especiales por negocio/socio
            const PARTNERS_DB = {
                other: { label: 'Otro negocio', price: 23, minBags: 6, bonusText: '' },
                cubitos_ela: { label: 'Cubitos Ela', price: 23, minBags: 10, bonusText: '' },
                coffee_shop: { label: 'Coffee Shop', price: 25, minBags: 1, bonusText: '' },
                luigi_restaurant: { label: 'Luigi Restaurant', price: 25, minBags: 1, bonusText: '' },
                noisita: { label: 'Noisita', price: 23, minBags: 5, bonusText: '' },
                pulperia_dayana: { label: 'Pulpería Dayana', price: 23, minBags: 5, bonusText: '' },
                pulperia_mya: { label: 'Pulpería M y A', price: 23, minBags: 15, bonusText: 'Bonificación de 3 libras de hielo' }
            };

            let selectedDelivery = 'Entrega a Domicilio / Ruta';
            let selectedUserType = 'Cliente Final';

            const form = document.getElementById('orderForm');
            const confirmationView = document.getElementById('confirmationView');
            const formAlert = document.getElementById('formAlert');
            const formAlertText = document.getElementById('formAlertText');

            const deliveryBtns = document.querySelectorAll('.delivery-btn');
            const addressWrapper = document.getElementById('addressWrapper');
            const addressInput = document.getElementById('address');

            const userTypeBtns = document.querySelectorAll('.user-type-btn');
            const clientNameWrapper = document.getElementById('clientNameWrapper');
            const clientNameInput = document.getElementById('clientName');
            const lockedPartnerCard = document.getElementById('lockedPartnerCard');
            const lockedPartnerName = document.getElementById('lockedPartnerName');
            const businessNameWrapper = document.getElementById('businessNameWrapper');
            const businessNameInput = document.getElementById('businessName');
            const customBusinessInputWrapper = document.getElementById('customBusinessInputWrapper');

            // Referencias de productos, totales, notas y pago
            const qtyInputs = {
                ice: document.getElementById('qtyIce'),
                water: document.getElementById('qtyWater')
            };
            const qtyBtns = document.querySelectorAll('.qty-btn');
            const icePriceBadge = document.getElementById('icePriceBadge');
            const wholesaleBanner = document.getElementById('wholesaleBanner');
            const totalBagsCount = document.getElementById('totalBagsCount');
            const estimatedTotal = document.getElementById('estimatedTotal');
            const orderNotes = document.getElementById('orderNotes');
            const charCounter = document.getElementById('charCounter');
            const payMethodRadios = document.querySelectorAll('input[name="payMethod"]');
            const bankDetailsBox = document.getElementById('bankDetailsBox');
            const copyAccountBtn = document.getElementById('copyAccountBtn');
            const bacAccountNumber = document.getElementById('bacAccountNumber');
            const copyFeedback = document.getElementById('copyFeedback');
            const newOrderBtn = document.getElementById('newOrderBtn');

            function showAlert(msg) {
                formAlertText.textContent = msg;
                formAlert.classList.remove('hidden');
                formAlert.scrollIntoView({ behavior: 'smooth', block: 'center' });
            }

            // Leer si el enlace trae ?socio=... para bloquear el sistema a ese único cliente
            const urlParams = new URLSearchParams(window.location.search);
            const urlPartnerKey = urlParams.get('socio');
            const lockedPartnerKey = (urlPartnerKey && PARTNERS_DB[urlPartnerKey] && urlPartnerKey !== 'other') ? urlPartnerKey : null;
            const userTypeGrid = document.querySelector('.user-type-btn').parentElement;

            if (lockedPartnerKey) {
                selectedUserType = 'Socio / Mayorista';
                userTypeGrid.classList.add('hidden');
                clientNameWrapper.classList.add('hidden');
                businessNameWrapper.classList.add('hidden');
                lockedPartnerCard.classList.remove('hidden');
                lockedPartnerName.textContent = PARTNERS_DB[lockedPartnerKey].label;
            }

            function hideAlert() {
                formAlert.classList.add('hidden');
            }

            // Selección de modalidad de entrega
            deliveryBtns.forEach(btn => {
                btn.addEventListener('click', () => {
                    selectedDelivery = btn.dataset.delivery;
                    deliveryBtns.forEach(b => {
                        b.classList.remove('border-glacier-600', 'bg-glacier-50');
                        b.classList.add('border-slate-200', 'bg-white');
                    });
                    btn.classList.remove('border-slate-200', 'bg-white');
                    btn.classList.add('border-glacier-600', 'bg-glacier-50');

                    if (selectedDelivery === 'Recoger en Planta') {
                        addressWrapper.classList.add('hidden');
                    } else {
                        addressWrapper.classList.remove('hidden');
                    }
                });
            });

            // Selección de tipo de cliente
            userTypeBtns.forEach(btn => {
                btn.addEventListener('click', () => {
                    selectedUserType = btn.dataset.usertype;
                    userTypeBtns.forEach(b => {
                        b.classList.remove('border-glacier-600', 'bg-glacier-50');
                        b.classList.add('border-slate-200', 'bg-white');
                    });
                    btn.classList.remove('border-slate-200', 'bg-white');
                    btn.classList.add('border-glacier-600', 'bg-glacier-50');

                    if (selectedUserType.includes('Socio')) {
                        businessNameWrapper.classList.remove('hidden');
                        clientNameWrapper.classList.add('hidden');
                    } else {
                        businessNameWrapper.classList.add('hidden');
                        clientNameWrapper.classList.remove('hidden');
                    }
                    updateTotals();
                });
            });

            // Mostrar/ocultar datos bancarios de BAC Credomatic
            payMethodRadios.forEach(radio => {
                radio.addEventListener('change', () => {
                    if (radio.value === 'Transferencia bancaria' && radio.checked) {
                        bankDetailsBox.classList.remove('hidden');
                    } else {
                        bankDetailsBox.classList.add('hidden');
                    }
                });
            });

            // Copiar número de cuenta
            copyAccountBtn.addEventListener('click', () => {
                const tempInput = document.createElement('input');
                tempInput.value = bacAccountNumber.textContent.trim();
                document.body.appendChild(tempInput);
                tempInput.select();
                document.execCommand('copy');
                document.body.removeChild(tempInput);
                copyFeedback.classList.remove('hidden');
                setTimeout(() => copyFeedback.classList.add('hidden'), 2500);
            });

            // Botones + / -
            qtyBtns.forEach(btn => {
                btn.addEventListener('click', () => {
                    const item = btn.dataset.item;
                    const delta = parseInt(btn.dataset.delta, 10);
                    const input = qtyInputs[item];
                    const nextVal = Math.max(0, (parseInt(input.value, 10) || 0) + delta);
                    input.value = nextVal;
                    updateTotals();
                });
            });

            Object.values(qtyInputs).forEach(input => {
                input.addEventListener('input', updateTotals);
            });

            // Contador de caracteres
            orderNotes.addEventListener('input', () => {
                charCounter.textContent = `${orderNotes.value.length} / 400`;
            });

            // Actualizar total estimado
            // Actualizar total estimado y tarifa automática de hielo
            function getCurrentPricing(iceQty) {
                const isSocio = Boolean(lockedPartnerKey) || selectedUserType.includes('Socio');
                const partnerKey = lockedPartnerKey || 'other';
                const rule = PARTNERS_DB[partnerKey] || PARTNERS_DB.other;
                const minBags = lockedPartnerKey ? rule.minBags : MIN_WHOLESALE_BAGS;
                const wholesalePrice = lockedPartnerKey ? rule.price : PRICES.iceWholesale;
                const qualifies = iceQty >= minBags;
                const unitPrice = qualifies ? wholesalePrice : PRICES.iceDetail;
                const bonus = (lockedPartnerKey && qualifies && rule.bonusText) ? rule.bonusText : '';
                return { rule, isSocio, partnerKey, minBags, wholesalePrice, qualifies, unitPrice, bonus };
            }

            function updateTotals() {
                const iceQty = Math.max(0, parseInt(qtyInputs.ice.value, 10) || 0);
                const waterQty = Math.max(0, parseInt(qtyInputs.water.value, 10) || 0);
                const pricing = getCurrentPricing(iceQty);

                if (pricing.qualifies) {
                    const bonusNote = pricing.bonus ? ` + ${pricing.bonus}` : '';
                    icePriceBadge.textContent = `✅ Tarifa aplicada: L ${pricing.unitPrice.toFixed(2)} c/u${bonusNote}`;
                    icePriceBadge.className = 'text-[11px] font-bold text-emerald-700 mt-1';
                    wholesaleBanner.className = 'rounded-xl bg-emerald-50 border border-emerald-200 px-3.5 py-2.5 text-xs text-emerald-900 flex items-center gap-2 transition';
                    wholesaleBanner.innerHTML = `<span>🎉</span><span><strong>¡Tarifa especial activa!</strong> Cada bolsa de hielo te queda a <strong>L ${pricing.unitPrice.toFixed(2)}</strong>${pricing.bonus ? ` y llevas <strong>${pricing.bonus}</strong>` : ''}.</span>`;
                } else {
                    icePriceBadge.textContent = `Precio actual: L ${pricing.unitPrice.toFixed(2)} c/u`;
                    icePriceBadge.className = 'text-[11px] font-bold text-glacier-700 mt-1';
                    wholesaleBanner.className = 'rounded-xl bg-glacier-50 border border-glacier-200 px-3.5 py-2.5 text-xs text-glacier-900/90 flex items-center gap-2 transition';
                    if (pricing.isSocio && pricing.partnerKey !== 'other') {
                        wholesaleBanner.innerHTML = `<span>💡</span><span><strong>${pricing.rule.label}:</strong> Al pedir <strong>${pricing.minBags} bolsas o más</strong>, el precio baja a <strong>L ${pricing.wholesalePrice}.00</strong>${pricing.rule.bonusText ? ` + <strong>${pricing.rule.bonusText}</strong>` : ''}.</span>`;
                    } else {
                        wholesaleBanner.innerHTML = `<span>💡</span><span><strong>Descuento automático:</strong> Al pedir <strong>${pricing.minBags} bolsas de hielo o más</strong>, el precio baja solo de <strong>L 28 a L ${pricing.wholesalePrice}</strong> por bolsa.</span>`;
                    }
                }

                const grandTotal = (iceQty * pricing.unitPrice) + (waterQty * PRICES.water);
                const totalItems = iceQty + waterQty;

                totalBagsCount.textContent = totalItems === 1 ? '1 artículo' : `${totalItems} artículos`;
                estimatedTotal.textContent = `L ${grandTotal.toFixed(2)}`;
            }

            // Construir enlace de WhatsApp en formato Ticket
            function buildOrderMessage(data) {
                const lines = [
                    `🧾 *TICKET DE PEDIDO · CUBITOS ELA*`,
                    `*Ticket:* ${data.ticketId}`,
                    `*Fecha:* ${data.dateStr}`,
                    `*Modalidad:* ${data.delivery}`,
                    `*Cliente:* ${data.userType}`,
                    data.fullName ? `*Nombre:* ${data.fullName}` : '',
                    `*Teléfono:* ${data.phone}`,
                    data.businessName ? `*Negocio:* ${data.businessName}` : '',
                    data.address && data.delivery !== 'Recoger en Planta' ? `*Dirección:* ${data.address}` : '',
                    `------------------------------`,
                    `*CANT | DESCRIPCIÓN | SUBTOTAL*`,
                    data.iceQty > 0 ? `${data.iceQty} x Hielo 5 lb (${data.isWholesale ? `Mayorista L${data.iceUnitPrice}` : 'Detalle L28'}) = L ${(data.iceQty * data.iceUnitPrice).toFixed(2)}` : '',
                    data.bonusText ? `🎁 *Bono:* ${data.bonusText}` : '',
                    data.waterQty > 0 ? `${data.waterQty} x Galón Agua Ela (L25) = L ${(data.waterQty * PRICES.water).toFixed(2)}` : '',
                    `------------------------------`,
                    `*TOTAL A PAGAR:* L ${data.grandTotal.toFixed(2)}`,
                    `*Método de pago:* ${data.payMethod}`,
                    data.payMethod === 'Transferencia bancaria' ? `*Banco:* BAC Credomatic (adjunto comprobante)` : '',
                    data.notes ? `\n*Notas:* ${data.notes}` : '',
                    `\n¡Gracias por preferir Cubitos Ela y Agua Purificada Ela!`
                ].filter(Boolean);

                return `https://wa.me/50493771412?text=${encodeURIComponent(lines.join('\n'))}`;
            }

            // Enviar pedido
            form.addEventListener('submit', (e) => {
                e.preventDefault();
                hideAlert();

                const iceQty = Math.max(0, parseInt(qtyInputs.ice.value, 10) || 0);
                const waterQty = Math.max(0, parseInt(qtyInputs.water.value, 10) || 0);
                const notes = orderNotes.value.trim();

                if (iceQty + waterQty === 0 && !notes) {
                    showAlert('Por favor agrega al menos un producto o escribe tu pedido en el cuadro de notas.');
                    return;
                }

                const phone = document.getElementById('phone').value.trim();
                const address = addressInput.value.trim();

                if (!phone) {
                    showAlert('Por favor ingresa tu número de celular o WhatsApp.');
                    document.getElementById('phone').focus();
                    return;
                }

                const payMethodEl = document.querySelector('input[name="payMethod"]:checked');
                const now = new Date();
                const ticketId = `ELA-${String(Math.floor(1000 + Math.random() * 9000))}`;
                const dateStr = now.toLocaleString('es-HN', { dateStyle: 'short', timeStyle: 'short' });
                const pricing = getCurrentPricing(iceQty);
                const grandTotal = (iceQty * pricing.unitPrice) + (waterQty * PRICES.water);

                const resolvedBusinessName = pricing.isSocio
                    ? (pricing.partnerKey !== 'other' ? pricing.rule.label : businessNameInput.value.trim())
                    : '';

                const data = {
                    ticketId,
                    dateStr,
                    delivery: selectedDelivery,
                    userType: selectedUserType,
                    fullName: pricing.isSocio ? '' : clientNameInput.value.trim(),
                    phone,
                    businessName: resolvedBusinessName,
                    address,
                    iceQty,
                    iceUnitPrice: pricing.unitPrice,
                    isWholesale: pricing.qualifies,
                    bonusText: pricing.bonus,
                    waterQty,
                    grandTotal,
                    notes,
                    payMethod: payMethodEl ? payMethodEl.value : 'Efectivo contra entrega'
                };

                const waUrl = buildOrderMessage(data);

                const summaryBox = document.getElementById('summaryBox');
                const rows = [
                    ['TICKET', `${data.ticketId} · ${data.dateStr}`],
                    ['MODALIDAD', data.delivery],
                    ['CLIENTE', data.fullName ? `${data.fullName} (${data.userType})` : data.userType],
                    ['TELÉFONO', data.phone],
                    data.businessName ? ['NEGOCIO', data.businessName] : null,
                    data.address && data.delivery !== 'Recoger en Planta' ? ['DIRECCIÓN', data.address] : null,
                    data.iceQty > 0 ? [`${data.iceQty}x Hielo 5 lb (L${data.iceUnitPrice})`, `L ${(data.iceQty * data.iceUnitPrice).toFixed(2)}`] : null,
                    data.bonusText ? ['BONIFICACIÓN', data.bonusText] : null,
                    data.waterQty > 0 ? [`${data.waterQty}x Galón Agua (L25)`, `L ${(data.waterQty * PRICES.water).toFixed(2)}`] : null,
                    data.notes ? ['NOTAS', data.notes] : null,
                    ['PAGO', data.payMethod],
                    ['TOTAL A PAGAR', `L ${data.grandTotal.toFixed(2)}`]
                ].filter(Boolean);

                summaryBox.innerHTML = `
                    <div class="text-center pb-2 border-b border-dashed border-slate-300">
                        <p class="font-extrabold text-glacier-900">CUBITOS ELA · AGUA PURIFICADA ELA</p>
                        <p class="text-[11px] text-slate-500">San Juan Pueblo, Atlántida · Tel: 9377-1412</p>
                    </div>
                ` + rows.map(([label, val]) => `
                    <div class="flex flex-col sm:flex-row sm:justify-between gap-0.5 sm:gap-4 border-b border-slate-200/70 pb-1.5 last:border-0 last:pb-0">
                        <span class="font-bold text-glacier-900 shrink-0">${label}:</span>
                        <span class="text-slate-700 sm:text-right break-words">${val.replace(/</g, '&lt;').replace(/>/g, '&gt;')}</span>
                    </div>
                `).join('');

                document.getElementById('confirmWaLink').href = waUrl;

                form.classList.add('hidden');
                confirmationView.classList.remove('hidden');
                confirmationView.scrollIntoView({ behavior: 'smooth', block: 'start' });

                window.open(waUrl, '_blank', 'noopener,noreferrer');
            });

            // Hacer otro pedido
            newOrderBtn.addEventListener('click', () => {
                form.reset();
                qtyInputs.ice.value = 0;
                qtyInputs.water.value = 0;
                charCounter.textContent = '0 / 400';
                bankDetailsBox.classList.add('hidden');
                updateTotals();
                confirmationView.classList.add('hidden');
                form.classList.remove('hidden');
                window.scrollTo({ top: 0, behavior: 'smooth' });
            });

            // Inicializar vista según enlace
            updateTotals();
        })();
    </script>
</body>
body>
