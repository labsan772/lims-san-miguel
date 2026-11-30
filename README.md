[index.html](https://github.com/user-attachments/files/35643932/index.html)
<!DOCTYPE html>
<html lang="es"><head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>LIMS Pro - Sistema de Gestión de Laboratorio Clínico</title>
    <!-- Tailwind CSS -->
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- Lucide Icons -->
    <script src="https://unpkg.com/lucide@latest"></script>
    <!-- html2canvas y jsPDF para exportación directa de PDF sin bloqueo en tablets/iframes -->
    <script src="https://cdnjs.cloudflare.com/ajax/libs/html2canvas/1.4.1/html2canvas.min.js"></script>
    <script src="https://cdnjs.cloudflare.com/ajax/libs/jspdf/2.5.1/jspdf.umd.min.js"></script>
    <!-- Google Fonts: Inter & JetBrains Mono -->
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600;700&amp;family=JetBrains+Mono:wght@400;500;600&amp;display=swap" rel="stylesheet">
    
    <script>
        tailwind.config = {
            theme: {
                extend: {
                    fontFamily: {
                        sans: ['Inter', 'sans-serif'],
                        mono: ['JetBrains Mono', 'monospace'],
                    },
                    colors: {
                        brand: {
                            50: '#f0f9ff',
                            100: '#e0f2fe',
                            200: '#bae6fd',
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
            background-color: #f8fafc;
            color: #0f172a;
        }
        
        ::-webkit-scrollbar {
            width: 6px;
            height: 6px;
        }
        ::-webkit-scrollbar-track {
            background: #f1f5f9;
        }
        ::-webkit-scrollbar-thumb {
            background: #cbd5e1;
            border-radius: 3px;
        }
        ::-webkit-scrollbar-thumb:hover {
            background: #94a3b8;
        }

        .report-sheet {
            background: white;
            width: 100%;
            max-width: 215mm;
            min-height: 270mm;
            padding: 28px 34px;
            border: 1px solid #e2e8f0;
            display: flex;
            flex-direction: column;
            justify-content: space-between;
            box-sizing: border-box;
        }

        .report-sheet + .report-sheet {
            margin-top: 24px;
        }

        @media print {
            @page {
                size: letter portrait;
                margin: 10mm;
            }
            html, body {
                height: auto !important;
                overflow: visible !important;
                background: white !important;
                -webkit-print-color-adjust: exact !important;
                print-color-adjust: exact !important;
            }
            #app, #toast, .no-print {
                display: none !important;
            }
            #modal-report {
                position: static !important;
                display: block !important;
                background: white !important;
                padding: 0 !important;
                overflow: visible !important;
            }
            #modal-report > div {
                box-shadow: none !important;
                max-height: none !important;
                overflow: visible !important;
                background: white !important;
            }
            #report-scroll-wrapper {
                padding: 0 !important;
                overflow: visible !important;
                display: block !important;
            }
            #print-area {
                width: 100% !important;
                max-width: 100% !important;
                min-height: auto !important;
                margin: 0 !important;
                padding: 0 !important;
                border: none !important;
                box-shadow: none !important;
            }
            .report-sheet {
                max-width: 100% !important;
                min-height: 250mm !important;
                margin: 0 !important;
                padding: 0 !important;
                border: none !important;
                box-shadow: none !important;
            }
            .report-sheet + .report-sheet {
                page-break-before: always !important;
                break-before: page !important;
                margin-top: 0 !important;
            }
        }
    </style>
</head>
<body class="antialiased selection:bg-brand-100 selection:text-brand-900">

    <!-- Pantalla de Inicio de Sesión Firebase -->
    <div id="firebase-login-screen" class="fixed inset-0 bg-slate-900 z-50 flex items-center justify-center p-4 hidden">
        <div class="bg-white rounded-2xl shadow-2xl max-w-md w-full p-6 sm:p-8 border border-slate-200">
            <div class="flex items-center gap-3 mb-5">
                <div class="w-11 h-11 rounded-xl bg-brand-600 text-white flex items-center justify-center shadow-md shrink-0">
                    <i data-lucide="shield-check" class="w-6 h-6"></i>
                </div>
                <div>
                    <h2 class="text-lg font-bold text-slate-900">SAN M — LIMS Pro</h2>
                    <p class="text-xs text-slate-500">Conexión nueva y limpia con Firebase</p>
                </div>
            </div>

            <form id="firebase-login-form" class="space-y-4">
                <div>
                    <label class="block text-xs font-semibold text-slate-700 uppercase mb-1">Correo electrónico</label>
                    <input type="email" id="fb-login-email" value="laboratorysanmiguel@gmail.com" required class="w-full px-3.5 py-2.5 border border-slate-300 rounded-xl text-sm focus:ring-2 focus:ring-brand-500 outline-none">
                </div>
                <div>
                    <label class="block text-xs font-semibold text-slate-700 uppercase mb-1">Contraseña</label>
                    <input type="password" id="fb-login-password" required placeholder="Ingresa tu contraseña" class="w-full px-3.5 py-2.5 border border-slate-300 rounded-xl text-sm focus:ring-2 focus:ring-brand-500 outline-none">
                </div>
                <p id="fb-login-error" class="text-xs text-red-600 font-medium min-h-[16px]"></p>
                <button type="submit" id="fb-login-btn" class="w-full bg-brand-600 hover:bg-brand-700 text-white font-semibold text-sm py-2.5 rounded-xl shadow transition-colors">
                    Iniciar sesión
                </button>
            </form>
        </div>
    </div>

    <!-- Contenedor Principal de la App -->
    <div id="app" class="flex h-screen overflow-hidden">
        
        <!-- Overlay móvil/tablet para menú -->
        <div id="mobile-overlay" onclick="toggleSidebar()" class="fixed inset-0 bg-slate-900/50 z-20 hidden lg:hidden backdrop-blur-xs transition-opacity"></div>

        <!-- Barra Lateral (Sidebar) -->
        <aside id="sidebar" class="fixed lg:static inset-y-0 left-0 z-30 w-64 bg-slate-900 text-slate-300 flex flex-col transition-transform duration-300 -translate-x-full lg:translate-x-0 border-r border-slate-800">
            <!-- Encabezado con Logo dinámico del Laboratorio -->
            <div class="p-5 border-b border-slate-800 flex items-center gap-3">
                <div id="sidebar-logo-container" class="w-10 h-10 rounded-xl bg-brand-600 flex items-center justify-center text-white font-bold shrink-0 overflow-hidden shadow-md">
                    <i data-lucide="flask-conical" class="w-6 h-6"></i>
                </div>
                <div class="min-w-0 flex-1">
                    <h1 id="sidebar-lab-name" class="text-white font-bold text-sm truncate">LABORATORIO DE ANALISIS CLINICO SAN MIGUEL SRL</h1>
                    <p id="sidebar-lab-subtitle" class="text-xs text-slate-400 truncate">Análisis Clínicos, Microbiología</p>
                </div>
                <button onclick="toggleSidebar()" class="lg:hidden text-slate-400 hover:text-white p-1 rounded-lg">
                    <i data-lucide="x" class="w-5 h-5"></i>
                </button>
            </div>

            <!-- Navegación Principal -->
            <nav class="flex-1 px-3 py-4 space-y-1 overflow-y-auto">
                <button onclick="navigateTo('dashboard')" data-nav="dashboard" class="nav-btn w-full flex items-center gap-3 px-3 py-2.5 rounded-xl text-sm font-medium text-slate-300 hover:bg-slate-800 hover:text-white transition-colors">
                    <i data-lucide="layout-dashboard" class="w-4 h-4"></i>
                    <span>Panel de Control</span>
                </button>
                <button onclick="navigateTo('patients')" data-nav="patients" class="nav-btn w-full flex items-center gap-3 px-3 py-2.5 rounded-xl text-sm font-medium text-slate-300 hover:bg-slate-800 hover:text-white transition-colors">
                    <i data-lucide="users" class="w-4 h-4"></i>
                    <span>Pacientes</span>
                </button>
                <button onclick="navigateTo('orders')" data-nav="orders" class="nav-btn w-full flex items-center gap-3 px-3 py-2.5 rounded-xl text-sm font-medium transition-colors bg-brand-600 text-white shadow-xs">
                    <i data-lucide="clipboard-list" class="w-4 h-4"></i>
                    <span>Órdenes y Resultados</span>
                </button>
                
                <div class="pt-4 pb-1 px-3 text-[11px] font-semibold uppercase tracking-wider text-slate-500">
                    Catálogo Clínico
                </div>
                <button onclick="navigateTo('catalog')" data-nav="catalog" class="nav-btn w-full flex items-center gap-3 px-3 py-2.5 rounded-xl text-sm font-medium text-slate-300 hover:bg-slate-800 hover:text-white transition-colors">
                    <i data-lucide="test-tubes" class="w-4 h-4"></i>
                    <span>Pruebas, Áreas y Perfiles</span>
                </button>

                <div class="pt-4 pb-1 px-3 text-[11px] font-semibold uppercase tracking-wider text-slate-500">
                    Administración
                </div>
                <button onclick="navigateTo('settings')" data-nav="settings" class="nav-btn w-full flex items-center gap-3 px-3 py-2.5 rounded-xl text-sm font-medium text-slate-300 hover:bg-slate-800 hover:text-white transition-colors">
                    <i data-lucide="settings" class="w-4 h-4"></i>
                    <span>Configuración y Logos</span>
                </button>

                <!-- Botón Portátil para llevar la App -->
                <div class="pt-4 px-1">
                    <button onclick="downloadPortableApp()" class="w-full flex items-center justify-center gap-2 px-3 py-2.5 rounded-xl text-xs font-semibold bg-emerald-600/20 text-emerald-300 border border-emerald-500/30 hover:bg-emerald-600 hover:text-white transition-all shadow-xs">
                        <i data-lucide="download-cloud" class="w-4 h-4 shrink-0"></i>
                        <span>Descargar App (.html)</span>
                    </button>
                </div>
            </nav>

            <!-- Pie de Sidebar -->
            <div class="p-4 border-t border-slate-800 text-xs text-slate-400 space-y-2">
                <div class="flex items-center justify-between">
                    <div class="flex items-center gap-2">
                        <span id="fb-sync-dot" class="w-2 h-2 rounded-full bg-emerald-500"></span>
                        <span id="fb-sync-text">En tiempo real</span>
                    </div>
                    <span class="font-mono text-[10px] bg-slate-800 px-1.5 py-0.5 rounded">LIMS v4.1</span>
                </div>
                <button onclick="logoutFirebase()" class="w-full text-left text-[11px] text-slate-400 hover:text-white flex items-center gap-1.5 pt-1">
                    <i data-lucide="log-out" class="w-3.5 h-3.5"></i>
                    <span>Cerrar sesión</span>
                </button>
            </div>
        </aside>

        <!-- Área de Contenido Principal -->
        <div class="flex-1 flex flex-col min-w-0 overflow-hidden">
            
            <!-- Barra Superior (Header) -->
            <header class="bg-white border-b border-slate-200 h-16 px-4 sm:px-6 flex items-center justify-between shrink-0">
                <div class="flex items-center gap-3">
                    <button onclick="toggleSidebar()" class="lg:hidden p-2 rounded-xl text-slate-600 hover:bg-slate-100">
                        <i data-lucide="menu" class="w-5 h-5"></i>
                    </button>
                    <h2 id="page-title" class="text-lg sm:text-xl font-bold text-slate-800 truncate">Órdenes y Resultados</h2>
                </div>
                
                <div class="flex items-center gap-2 sm:gap-3">
                    <button onclick="openNewOrderModal()" class="inline-flex items-center gap-2 bg-brand-600 hover:bg-brand-700 text-white text-xs sm:text-sm font-medium px-3.5 py-2 rounded-xl shadow-xs transition-colors">
                        <i data-lucide="plus-circle" class="w-4 h-4"></i>
                        <span>Nueva Orden</span>
                    </button>
                    <button onclick="openPatientModal()" class="inline-flex items-center gap-2 bg-slate-100 hover:bg-slate-200 text-slate-700 text-xs sm:text-sm font-medium px-3.5 py-2 rounded-xl transition-colors">
                        <i data-lucide="user-plus" class="w-4 h-4"></i>
                        <span class="hidden sm:inline">Nuevo Paciente</span>
                    </button>
                </div>
            </header>

            <!-- Contenedor de Vistas Dinámicas -->
            <main id="main-content" class="flex-1 overflow-y-auto p-4 sm:p-6 lg:p-8"></main>
        </div>
    </div>

    <!-- ===================================================================== -->
    <!-- MODALES DEL SISTEMA                                                   -->
    <!-- ===================================================================== -->

    <!-- 1. Modal Paciente -->
    <div id="modal-patient" class="fixed inset-0 bg-slate-900/60 z-40 hidden items-center justify-center p-4 backdrop-blur-xs">
        <div class="bg-white rounded-2xl shadow-xl max-w-2xl w-full max-h-[90vh] flex flex-col overflow-hidden">
            <div class="px-6 py-4 border-b border-slate-200 flex items-center justify-between bg-slate-50">
                <h3 id="modal-patient-title" class="font-bold text-slate-800 text-lg">Registrar Nuevo Paciente</h3>
                <button onclick="closeModal('modal-patient')" class="text-slate-400 hover:text-slate-600 p-1 rounded-lg">
                    <i data-lucide="x" class="w-5 h-5"></i>
                </button>
            </div>
            <form id="form-patient" onsubmit="savePatient(event)" class="p-6 overflow-y-auto space-y-4">
                <input type="hidden" id="patient-id">
                <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
                    <div class="sm:col-span-2">
                        <label class="block text-xs font-semibold text-slate-700 uppercase mb-1">Nombre Completo *</label>
                        <input type="text" id="patient-name" required placeholder="Ej. María Fernanda López Quispe" class="w-full px-3.5 py-2 border border-slate-300 rounded-xl text-sm focus:ring-2 focus:ring-brand-500 outline-none">
                    </div>
                    <div>
                        <label class="block text-xs font-semibold text-slate-700 uppercase mb-1">CI / Documento de Identidad *</label>
                        <input type="text" id="patient-ci" required placeholder="Ej. 8473920 LP" class="w-full px-3.5 py-2 border border-slate-300 rounded-xl text-sm focus:ring-2 focus:ring-brand-500 outline-none">
                    </div>
                    <div>
                        <label class="block text-xs font-semibold text-slate-700 uppercase mb-1">Sexo *</label>
                        <select id="patient-sex" required class="w-full px-3.5 py-2 border border-slate-300 rounded-xl text-sm focus:ring-2 focus:ring-brand-500 outline-none bg-white">
                            <option value="F">Femenino</option>
                            <option value="M">Masculino</option>
                        </select>
                    </div>
                    <div>
                        <label class="block text-xs font-semibold text-slate-700 uppercase mb-1">Fecha de Nacimiento *</label>
                        <input type="date" id="patient-dob" required onchange="updateCalculatedAge()" class="w-full px-3.5 py-2 border border-slate-300 rounded-xl text-sm focus:ring-2 focus:ring-brand-500 outline-none">
                    </div>
                    <div>
                        <label class="block text-xs font-semibold text-slate-700 uppercase mb-1">Edad</label>
                        <input type="text" id="patient-age-display" readonly placeholder="Automático" class="w-full px-3.5 py-2 border border-slate-200 bg-slate-50 rounded-xl text-sm text-slate-600 font-medium">
                    </div>
                    <div>
                        <label class="block text-xs font-semibold text-slate-700 uppercase mb-1">Número de Celular / WhatsApp</label>
                        <input type="tel" id="patient-phone" placeholder="Ej. 71234567" class="w-full px-3.5 py-2 border border-slate-300 rounded-xl text-sm focus:ring-2 focus:ring-brand-500 outline-none">
                    </div>
                    <div>
                        <label class="block text-xs font-semibold text-slate-700 uppercase mb-1">Correo Electrónico</label>
                        <input type="email" id="patient-email" placeholder="paciente@correo.com" class="w-full px-3.5 py-2 border border-slate-300 rounded-xl text-sm focus:ring-2 focus:ring-brand-500 outline-none">
                    </div>
                    <div class="sm:col-span-2">
                        <label class="block text-xs font-semibold text-slate-700 uppercase mb-1">Residencia / Domicilio</label>
                        <input type="text" id="patient-address" placeholder="Ej. Barrio Lourdes, Calle Sucre #123, Tarija" class="w-full px-3.5 py-2 border border-slate-300 rounded-xl text-sm focus:ring-2 focus:ring-brand-500 outline-none">
                    </div>
                    <div class="sm:col-span-2">
                        <label class="block text-xs font-semibold text-slate-700 uppercase mb-1">Médico Solicitante</label>
                        <input type="text" id="patient-doctor" placeholder="Ej. Dr. Carlos Mendoza / Particular" class="w-full px-3.5 py-2 border border-slate-300 rounded-xl text-sm focus:ring-2 focus:ring-brand-500 outline-none">
                    </div>
                </div>
                <div class="pt-4 border-t border-slate-200 flex justify-end gap-3">
                    <button type="button" onclick="closeModal('modal-patient')" class="px-4 py-2 text-sm font-medium text-slate-700 bg-slate-100 hover:bg-slate-200 rounded-xl">Cancelar</button>
                    <button type="submit" class="px-5 py-2 text-sm font-medium text-white bg-brand-600 hover:bg-brand-700 rounded-xl shadow-xs">Guardar Paciente</button>
                </div>
            </form>
        </div>
    </div>

    <!-- 2. Modal Área Clínica -->
    <div id="modal-area" class="fixed inset-0 bg-slate-900/60 z-40 hidden items-center justify-center p-4 backdrop-blur-xs">
        <div class="bg-white rounded-2xl shadow-xl max-w-md w-full overflow-hidden">
            <div class="px-6 py-4 border-b border-slate-200 flex items-center justify-between bg-slate-50">
                <h3 id="modal-area-title" class="font-bold text-slate-800 text-lg">Nueva Área Clínica</h3>
                <button onclick="closeModal('modal-area')" class="text-slate-400 hover:text-slate-600 p-1 rounded-lg">
                    <i data-lucide="x" class="w-5 h-5"></i>
                </button>
            </div>
            <form id="form-area" onsubmit="saveArea(event)" class="p-6 space-y-4">
                <input type="hidden" id="area-id">
                <div>
                    <label class="block text-xs font-semibold text-slate-700 uppercase mb-1">Nombre del Área *</label>
                    <input type="text" id="area-name" required placeholder="Ej. Hematología, Química Sanguínea..." class="w-full px-3.5 py-2 border border-slate-300 rounded-xl text-sm focus:ring-2 focus:ring-brand-500 outline-none">
                </div>
                <div>
                    <label class="block text-xs font-semibold text-slate-700 uppercase mb-1">Descripción / Notas del Área</label>
                    <input type="text" id="area-desc" placeholder="Ej. Estudio de elementos formes de la sangre" class="w-full px-3.5 py-2 border border-slate-300 rounded-xl text-sm focus:ring-2 focus:ring-brand-500 outline-none">
                </div>
                <div class="pt-4 border-t border-slate-200 flex justify-end gap-3">
                    <button type="button" onclick="closeModal('modal-area')" class="px-4 py-2 text-sm font-medium text-slate-700 bg-slate-100 hover:bg-slate-200 rounded-xl">Cancelar</button>
                    <button type="submit" class="px-5 py-2 text-sm font-medium text-white bg-brand-600 hover:bg-brand-700 rounded-xl">Guardar Área</button>
                </div>
            </form>
        </div>
    </div>

    <!-- 3. Modal Prueba Individual -->
    <div id="modal-test" class="fixed inset-0 bg-slate-900/60 z-40 hidden items-center justify-center p-4 backdrop-blur-xs">
        <div class="bg-white rounded-2xl shadow-xl max-w-2xl w-full max-h-[90vh] flex flex-col overflow-hidden">
            <div class="px-6 py-4 border-b border-slate-200 flex items-center justify-between bg-slate-50">
                <h3 id="modal-test-title" class="font-bold text-slate-800 text-lg">Nueva Prueba de Laboratorio</h3>
                <button onclick="closeModal('modal-test')" class="text-slate-400 hover:text-slate-600 p-1 rounded-lg">
                    <i data-lucide="x" class="w-5 h-5"></i>
                </button>
            </div>
            <form id="form-test" onsubmit="saveTest(event)" class="p-6 overflow-y-auto space-y-4">
                <input type="hidden" id="test-id">
                <div class="grid grid-cols-1 sm:grid-cols-3 gap-4">
                    <div>
                        <label class="block text-xs font-semibold text-slate-700 uppercase mb-1">Código *</label>
                        <input type="text" id="test-code" required placeholder="Ej. GLU-01" class="w-full px-3.5 py-2 border border-slate-300 rounded-xl text-sm font-mono uppercase focus:ring-2 focus:ring-brand-500 outline-none">
                    </div>
                    <div class="sm:col-span-2">
                        <label class="block text-xs font-semibold text-slate-700 uppercase mb-1">Nombre de la Prueba *</label>
                        <input type="text" id="test-name" required placeholder="Ej. Glucosa Basal" class="w-full px-3.5 py-2 border border-slate-300 rounded-xl text-sm focus:ring-2 focus:ring-brand-500 outline-none">
                    </div>
                    <div class="sm:col-span-2">
                        <label class="block text-xs font-semibold text-slate-700 uppercase mb-1">Área Clínica *</label>
                        <select id="test-area" required class="w-full px-3.5 py-2 border border-slate-300 rounded-xl text-sm bg-white focus:ring-2 focus:ring-brand-500 outline-none"></select>
                    </div>
                    <div>
                        <label class="block text-xs font-semibold text-slate-700 uppercase mb-1">Precio</label>
                        <input type="number" step="0.01" id="test-price" required value="0" class="w-full px-3.5 py-2 border border-slate-300 rounded-xl text-sm focus:ring-2 focus:ring-brand-500 outline-none">
                    </div>
                    <div>
                        <label class="block text-xs font-semibold text-slate-700 uppercase mb-1">Unidad de Medida</label>
                        <input type="text" id="test-unit" placeholder="Ej. mg/dL, g/dL, %" class="w-full px-3.5 py-2 border border-slate-300 rounded-xl text-sm focus:ring-2 focus:ring-brand-500 outline-none">
                    </div>
                    <div class="sm:col-span-2">
                        <label class="block text-xs font-semibold text-slate-700 uppercase mb-1">Metodología Analítica por Defecto</label>
                        <input type="text" id="test-method" placeholder="Ej. Enzimático Colorimétrico (GOD-PAP), Cinético UV, ELISA" class="w-full px-3.5 py-2 border border-slate-300 rounded-xl text-sm focus:ring-2 focus:ring-brand-500 outline-none">
                    </div>
                </div>

                <!-- Valores de Referencia -->
                <div class="bg-slate-50 p-4 rounded-xl border border-slate-200 space-y-3">
                    <div class="flex flex-wrap items-center justify-between gap-2">
                        <span class="text-xs font-bold uppercase text-slate-700">Configuración de Valores de Referencia</span>
                        <select id="test-ref-type" onchange="toggleRefTypeFields()" class="text-xs border border-slate-300 rounded-lg px-2.5 py-1.5 bg-white font-medium">
                            <option value="numeric_general">Rango Numérico General</option>
                            <option value="numeric_sex">Rango Numérico por Sexo (H/M)</option>
                            <option value="text">Texto Libre / Cualitativo</option>
                        </select>
                    </div>

                    <div id="ref-numeric-general" class="grid grid-cols-2 gap-3">
                        <div>
                            <label class="block text-[11px] font-medium text-slate-600 mb-1">Valor Mínimo Normal</label>
                            <input type="number" step="any" id="test-min" placeholder="Ej. 70" class="w-full px-3 py-1.5 border border-slate-300 rounded-lg text-sm bg-white">
                        </div>
                        <div>
                            <label class="block text-[11px] font-medium text-slate-600 mb-1">Valor Máximo Normal</label>
                            <input type="number" step="any" id="test-max" placeholder="Ej. 110" class="w-full px-3 py-1.5 border border-slate-300 rounded-lg text-sm bg-white">
                        </div>
                    </div>

                    <div id="ref-numeric-sex" class="hidden space-y-2">
                        <div class="grid grid-cols-2 gap-3">
                            <div>
                                <label class="block text-[11px] font-medium text-blue-700 mb-1">Masculino - Mínimo</label>
                                <input type="number" step="any" id="test-min-m" placeholder="Ej. 13.5" class="w-full px-3 py-1.5 border border-slate-300 rounded-lg text-sm bg-white">
                            </div>
                            <div>
                                <label class="block text-[11px] font-medium text-blue-700 mb-1">Masculino - Máximo</label>
                                <input type="number" step="any" id="test-max-m" placeholder="Ej. 17.5" class="w-full px-3 py-1.5 border border-slate-300 rounded-lg text-sm bg-white">
                            </div>
                        </div>
                        <div class="grid grid-cols-2 gap-3">
                            <div>
                                <label class="block text-[11px] font-medium text-pink-700 mb-1">Femenino - Mínimo</label>
                                <input type="number" step="any" id="test-min-f" placeholder="Ej. 12.0" class="w-full px-3 py-1.5 border border-slate-300 rounded-lg text-sm bg-white">
                            </div>
                            <div>
                                <label class="block text-[11px] font-medium text-pink-700 mb-1">Femenino - Máximo</label>
                                <input type="number" step="any" id="test-max-f" placeholder="Ej. 15.5" class="w-full px-3 py-1.5 border border-slate-300 rounded-lg text-sm bg-white">
                            </div>
                        </div>
                    </div>

                    <div>
                        <label class="block text-[11px] font-medium text-slate-600 mb-1">Texto de Referencia Impreso (Opcional si es numérico, obligatorio si es cualitativo)</label>
                        <textarea id="test-ref-text" rows="2" placeholder="Ej. Negativo / No Reactivo, o detalle clínico..." class="w-full px-3 py-1.5 border border-slate-300 rounded-lg text-sm bg-white"></textarea>
                    </div>
                </div>

                <div class="pt-4 border-t border-slate-200 flex justify-end gap-3">
                    <button type="button" onclick="closeModal('modal-test')" class="px-4 py-2 text-sm font-medium text-slate-700 bg-slate-100 hover:bg-slate-200 rounded-xl">Cancelar</button>
                    <button type="submit" class="px-5 py-2 text-sm font-medium text-white bg-brand-600 hover:bg-brand-700 rounded-xl">Guardar Prueba</button>
                </div>
            </form>
        </div>
    </div>

    <!-- 4. Modal Perfil / Paquete de Pruebas -->
    <div id="modal-profile" class="fixed inset-0 bg-slate-900/60 z-40 hidden items-center justify-center p-4 backdrop-blur-xs">
        <div class="bg-white rounded-2xl shadow-xl max-w-2xl w-full max-h-[90vh] flex flex-col overflow-hidden">
            <div class="px-6 py-4 border-b border-slate-200 flex items-center justify-between bg-slate-50">
                <h3 id="modal-profile-title" class="font-bold text-slate-800 text-lg">Crear / Editar Perfil Clínico</h3>
                <button onclick="closeModal('modal-profile')" class="text-slate-400 hover:text-slate-600 p-1 rounded-lg">
                    <i data-lucide="x" class="w-5 h-5"></i>
                </button>
            </div>
            <form id="form-profile" onsubmit="saveProfile(event)" class="p-6 overflow-y-auto space-y-4">
                <input type="hidden" id="profile-id">
                <div class="grid grid-cols-1 sm:grid-cols-3 gap-4">
                    <div>
                        <label class="block text-xs font-semibold text-slate-700 uppercase mb-1">Código Perfil *</label>
                        <input type="text" id="profile-code" required placeholder="Ej. PRF-LIP" class="w-full px-3.5 py-2 border border-slate-300 rounded-xl text-sm font-mono uppercase focus:ring-2 focus:ring-brand-500 outline-none">
                    </div>
                    <div class="sm:col-span-2">
                        <label class="block text-xs font-semibold text-slate-700 uppercase mb-1">Nombre del Perfil *</label>
                        <input type="text" id="profile-name" required placeholder="Ej. Perfil Lipídico Completo" class="w-full px-3.5 py-2 border border-slate-300 rounded-xl text-sm focus:ring-2 focus:ring-brand-500 outline-none">
                    </div>
                    <div class="sm:col-span-2">
                        <label class="block text-xs font-semibold text-slate-700 uppercase mb-1">Descripción</label>
                        <input type="text" id="profile-desc" placeholder="Ej. Evaluación de riesgo cardiovascular y lípidos" class="w-full px-3.5 py-2 border border-slate-300 rounded-xl text-sm focus:ring-2 focus:ring-brand-500 outline-none">
                    </div>
                    <div>
                        <label class="block text-xs font-semibold text-slate-700 uppercase mb-1">Precio Paquete *</label>
                        <input type="number" step="0.01" id="profile-price" required value="0" class="w-full px-3.5 py-2 border border-slate-300 rounded-xl text-sm focus:ring-2 focus:ring-brand-500 outline-none">
                    </div>
                </div>

                <div>
                    <label class="block text-xs font-semibold text-slate-700 uppercase mb-2">Seleccione las Pruebas que componen este Perfil *</label>
                    <input type="text" id="profile-test-search" onkeyup="filterProfileTestsList()" placeholder="Buscar prueba por nombre o área..." class="w-full px-3 py-2 mb-2 border border-slate-300 rounded-xl text-xs">
                    <div id="profile-tests-checklist" class="max-h-56 overflow-y-auto border border-slate-200 rounded-xl p-3 space-y-1.5 bg-slate-50"></div>
                </div>

                <div class="pt-4 border-t border-slate-200 flex justify-end gap-3">
                    <button type="button" onclick="closeModal('modal-profile')" class="px-4 py-2 text-sm font-medium text-slate-700 bg-slate-100 hover:bg-slate-200 rounded-xl">Cancelar</button>
                    <button type="submit" class="px-5 py-2 text-sm font-medium text-white bg-brand-600 hover:bg-brand-700 rounded-xl">Guardar Perfil</button>
                </div>
            </form>
        </div>
    </div>

    <!-- 5. Modal Nueva Orden de Laboratorio -->
    <div id="modal-new-order" class="fixed inset-0 bg-slate-900/60 z-40 items-center justify-center p-4 backdrop-blur-xs hidden">
        <div class="bg-white rounded-2xl shadow-xl max-w-3xl w-full max-h-[92vh] flex flex-col overflow-hidden">
            <div class="px-6 py-4 border-b border-slate-200 flex items-center justify-between bg-slate-50">
                <h3 class="font-bold text-slate-800 text-lg">Crear Nueva Orden de Análisis</h3>
                <button onclick="closeModal('modal-new-order')" class="text-slate-400 hover:text-slate-600 p-1 rounded-lg">
                    <i data-lucide="x" class="w-5 h-5"></i>
                </button>
            </div>
            <form id="form-new-order" onsubmit="createOrder(event)" class="p-6 overflow-y-auto space-y-5">
                <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
                    <div>
                        <label class="block text-xs font-semibold text-slate-700 uppercase mb-1">Paciente *</label>
                        <select id="order-patient-id" required onchange="onOrderPatientChange()" class="w-full px-3.5 py-2 border border-slate-300 rounded-xl text-sm bg-white focus:ring-2 focus:ring-brand-500 outline-none"></select>
                    </div>
                    <div>
                        <label class="block text-xs font-semibold text-slate-700 uppercase mb-1">Médico Solicitante</label>
                        <input type="text" id="order-doctor" placeholder="Nombre del médico o Particular" class="w-full px-3.5 py-2 border border-slate-300 rounded-xl text-sm focus:ring-2 focus:ring-brand-500 outline-none">
                    </div>
                    <div>
                        <label class="block text-xs font-semibold text-slate-700 uppercase mb-1">Número de Celular</label>
                        <input type="tel" id="order-phone" placeholder="Ej. 71234567" class="w-full px-3.5 py-2 border border-slate-300 rounded-xl text-sm focus:ring-2 focus:ring-brand-500 outline-none">
                    </div>
                    <div>
                        <label class="block text-xs font-semibold text-slate-700 uppercase mb-1">Residencia / Domicilio</label>
                        <input type="text" id="order-address" placeholder="Dirección o residencia del paciente" class="w-full px-3.5 py-2 border border-slate-300 rounded-xl text-sm focus:ring-2 focus:ring-brand-500 outline-none">
                    </div>
                </div>

                <!-- Resumen de Edad y Sexo separados del paciente seleccionado -->
                <div id="order-patient-demographics" class="bg-slate-50 border border-slate-200 rounded-xl px-4 py-2.5 grid grid-cols-2 sm:grid-cols-4 gap-3 text-xs">
                    <div><span class="text-slate-500 block">Edad</span><strong id="order-pat-age" class="text-slate-800">-</strong></div>
                    <div><span class="text-slate-500 block">Sexo</span><strong id="order-pat-sex" class="text-slate-800">-</strong></div>
                    <div><span class="text-slate-500 block">Celular</span><strong id="order-pat-phone-preview" class="text-slate-800 font-mono">-</strong></div>
                    <div><span class="text-slate-500 block">Residencia / Domicilio</span><strong id="order-pat-address-preview" class="text-slate-800 truncate block">-</strong></div>
                </div>

                <div class="grid grid-cols-1 md:grid-cols-2 gap-4">
                    <div class="border border-slate-200 rounded-xl p-3.5 bg-slate-50/70">
                        <h4 class="text-xs font-bold uppercase text-brand-700 mb-2 flex items-center gap-1.5">
                            <i data-lucide="layers" class="w-3.5 h-3.5"></i> Perfiles / Paquetes
                        </h4>
                        <div id="order-profiles-list" class="space-y-1.5 max-h-48 overflow-y-auto"></div>
                    </div>

                    <div class="border border-slate-200 rounded-xl p-3.5 bg-slate-50/70">
                        <h4 class="text-xs font-bold uppercase text-slate-700 mb-2 flex items-center gap-1.5">
                            <i data-lucide="test-tube-2" class="w-3.5 h-3.5"></i> Pruebas Individuales
                        </h4>
                        <input type="text" id="order-test-filter" onkeyup="filterOrderTests()" placeholder="Filtrar pruebas..." class="w-full px-2.5 py-1.5 mb-2 text-xs border border-slate-300 rounded-lg bg-white">
                        <div id="order-tests-list" class="space-y-1.5 max-h-40 overflow-y-auto"></div>
                    </div>
                </div>

                <div class="bg-brand-50/70 border border-brand-200 rounded-xl p-4 flex flex-col sm:flex-row sm:items-center justify-between gap-3">
                    <div>
                        <p class="text-xs font-semibold text-brand-900">Pruebas incluidas en la orden: <span id="order-selected-count" class="font-bold">0</span></p>
                        <p id="order-selected-summary" class="text-xs text-slate-600 mt-0.5 line-clamp-1">Ninguna seleccionada aún</p>
                    </div>
                    <div class="text-right">
                        <span class="text-xs text-slate-500 block">Total Estimado</span>
                        <span id="order-total-price" class="text-xl font-bold text-brand-700 font-mono">Bs. 0.00</span>
                    </div>
                </div>

                <div class="pt-3 border-t border-slate-200 flex justify-end gap-3">
                    <button type="button" onclick="closeModal('modal-new-order')" class="px-4 py-2 text-sm font-medium text-slate-700 bg-slate-100 hover:bg-slate-200 rounded-xl">Cancelar</button>
                    <button type="submit" class="px-5 py-2 text-sm font-medium text-white bg-brand-600 hover:bg-brand-700 rounded-xl shadow-xs">Generar Orden</button>
                </div>
            </form>
        </div>
    </div>

    <!-- 6. Modal Captura de Resultados + Metodología usada en cada prueba/resultado -->
    <div id="modal-results" class="fixed inset-0 bg-slate-900/60 z-40 hidden items-center justify-center p-4 backdrop-blur-xs">
        <div class="bg-white rounded-2xl shadow-xl max-w-4xl w-full max-h-[92vh] flex flex-col overflow-hidden">
            <div class="px-6 py-4 border-b border-slate-200 flex items-center justify-between bg-slate-50">
                <div>
                    <h3 class="font-bold text-slate-800 text-lg">Captura y Validación de Resultados</h3>
                    <p id="results-modal-subtitle" class="text-xs text-slate-500"></p>
                </div>
                <button onclick="closeModal('modal-results')" class="text-slate-400 hover:text-slate-600 p-1 rounded-lg">
                    <i data-lucide="x" class="w-5 h-5"></i>
                </button>
            </div>
            <div id="results-modal-body" class="p-6 overflow-y-auto space-y-6 flex-1"></div>
            <div class="px-6 py-4 border-t border-slate-200 bg-slate-50 flex flex-wrap items-center justify-between gap-3">
                <div class="flex items-center gap-2">
                    <input type="checkbox" id="results-validate-checkbox" class="w-4 h-4 text-emerald-600 rounded border-slate-300">
                    <label for="results-validate-checkbox" class="text-sm font-semibold text-slate-700">Marcar orden como VALIDADA CLÍNICAMENTE</label>
                </div>
                <div class="flex flex-wrap gap-2.5">
                    <button type="button" onclick="closeModal('modal-results')" class="px-4 py-2 text-sm font-medium text-slate-700 bg-white border border-slate-300 hover:bg-slate-100 rounded-xl">Cerrar</button>
                    <button type="button" onclick="saveOrderResults(false)" class="px-4 py-2 text-sm font-medium text-brand-700 bg-brand-100 hover:bg-brand-200 rounded-xl">Guardar Borrador</button>
                    <button type="button" onclick="saveOrderResults(true)" class="px-5 py-2 text-sm font-medium text-white bg-emerald-600 hover:bg-emerald-700 rounded-xl shadow-xs flex items-center gap-1.5">
                        <i data-lucide="check-circle" class="w-4 h-4"></i> Validar Clínicamente
                    </button>
                </div>
            </div>
        </div>
    </div>

    <!-- 7. Modal Vista Previa de Informe Clínico -->
    <div id="modal-report" class="fixed inset-0 bg-slate-900/75 z-50 items-center justify-center p-2 sm:p-6 backdrop-blur-xs hidden">
        <div class="bg-slate-100 rounded-2xl shadow-2xl max-w-4xl w-full max-h-[95vh] flex flex-col overflow-hidden">
            <div class="no-print px-4 sm:px-6 py-3.5 bg-slate-900 text-white flex flex-wrap items-center justify-between gap-3 shrink-0">
                <div class="flex flex-wrap items-center gap-2.5">
                    <i data-lucide="file-text" class="w-5 h-5 text-brand-400"></i>
                    <span class="font-semibold text-sm sm:text-base">Informe Clínico</span>
                    <div class="flex items-center gap-1.5 bg-slate-800 px-2.5 py-1 rounded-xl border border-slate-700 text-xs">
                        <span class="text-slate-300">Hoja por:</span>
                        <select id="report-group-mode" onchange="changeReportGroupMode(this.value)" class="bg-slate-900 text-white font-semibold rounded-lg px-2 py-0.5 border border-slate-600 outline-none">
                            <option value="area">Categoría / Área</option>
                            <option value="profile">Perfil Clínico</option>
                        </select>
                    </div>
                </div>
                <div class="flex items-center gap-2">
                    <button id="btn-save-pdf" onclick="generateReportPDF()" class="inline-flex items-center gap-2 bg-emerald-600 hover:bg-emerald-500 text-white text-xs sm:text-sm font-semibold px-3.5 py-2 rounded-xl shadow transition-colors">
                        <i data-lucide="file-down" class="w-4 h-4"></i>
                        <span>Guardar PDF</span>
                    </button>
                    <button onclick="handleSmartPrint()" class="inline-flex items-center gap-2 bg-brand-600 hover:bg-brand-500 text-white text-xs sm:text-sm font-semibold px-3.5 py-2 rounded-xl shadow transition-colors">
                        <i data-lucide="printer" class="w-4 h-4"></i>
                        <span>Imprimir</span>
                    </button>
                    <button onclick="closeModal('modal-report')" class="p-2 text-slate-400 hover:text-white rounded-xl ml-1">
                        <i data-lucide="x" class="w-5 h-5"></i>
                    </button>
                </div>
            </div>

            <div id="pdf-fallback-bar" class="no-print hidden bg-amber-50 border-b border-amber-200 px-4 sm:px-6 py-3 flex flex-col sm:flex-row sm:items-center justify-between gap-2 text-xs text-amber-950">
                <div class="flex items-center gap-2">
                    <i data-lucide="info" class="w-4 h-4 text-amber-600 shrink-0"></i>
                    <span id="pdf-fallback-msg" class="font-medium">PDF generado con éxito.</span>
                </div>
                <div id="pdf-fallback-links" class="flex items-center gap-2 shrink-0"></div>
            </div>

            <div id="report-scroll-wrapper" class="flex-1 overflow-y-auto p-4 sm:p-8 flex flex-col items-center">
                <div id="print-area" class="w-full max-w-[215mm]"></div>
            </div>
        </div>
    </div>

    <!-- Notificación Toast -->
    <div id="toast" class="fixed bottom-5 right-5 z-50 transform translate-y-20 opacity-0 transition-all duration-300 bg-slate-900 text-white px-4 py-3 rounded-xl shadow-lg flex items-center gap-3 text-sm font-medium pointer-events-none">
        <i data-lucide="check-circle" id="toast-icon" class="w-5 h-5 text-emerald-400"></i>
        <span id="toast-message">Notificación</span>
    </div>

    <!-- ===================================================================== -->
    <!-- LÓGICA DE LA APLICACIÓN + CONEXIÓN NUEVA EN FIREBASE                 -->
    <!-- ===================================================================== -->
    <script type="module">
        import { initializeApp } from "https://www.gstatic.com/firebasejs/11.6.0/firebase-app.js";
        import {
            getAuth,
            signInWithEmailAndPassword,
            signOut,
            onAuthStateChanged
        } from "https://www.gstatic.com/firebasejs/11.6.0/firebase-auth.js";
        import {
            getDatabase,
            ref,
            set,
            onValue
        } from "https://www.gstatic.com/firebasejs/11.6.0/firebase-database.js";

        const STORAGE_KEY = 'lims_clinico_db_v4';
        const DB_PATH = 'lims_san_miguel/v4/database';

        const firebaseConfig = {
            apiKey: "AIzaSyBGHuoxMPObgIEv9JFev_onTMe3LGbSMsQ",
            authDomain: "lims-laboratorio-9db40.firebaseapp.com",
            databaseURL: "https://lims-laboratorio-9db40-default-rtdb.firebaseio.com",
            projectId: "lims-laboratorio-9db40",
            storageBucket: "lims-laboratorio-9db40.firebasestorage.app",
            messagingSenderId: "912836504380",
            appId: "1:912836504380:web:ee95e1895fcb504ce28c39",
            measurementId: "G-DH8GX1P3TC"
        };

        const fbApp = initializeApp(firebaseConfig);
        const fbAuth = getAuth(fbApp);
        const fbDb = getDatabase(fbApp);

        const DEFAULT_SETTINGS = {
            name: 'Laboratorio Clínico San Miguel',
            subtitle: 'Análisis Clínicos, Microbiología y Diagnóstico Molecular',
            address: 'Tarija, Bolivia',
            phone: '+591',
            email: 'laboratorysanmiguel@gmail.com',
            directorName: 'Lic. Isael Marcelo Quiroga Castro',
            directorTitle: 'Licenciado en Bioquímica',
            currency: 'Bs.',
            logo: '',
            logoWidth: 56,
            signature: '',
            signatureHeight: 48
        };

        let db = {
            settings: { ...DEFAULT_SETTINGS },
            areas: [],
            tests: [],
            profiles: [],
            patients: [],
            orders: []
        };

        let currentView = 'dashboard';
        let activeOrderIdForResults = null;
        let currentReportOrderId = null;
        let reportGroupMode = 'area';
        let patientSearchQuery = '';
        let catalogTab = 'tests';
        let orderFilterStatus = 'all';
        let unsubscribeRealtime = null;
        let hasInitialCloudLoad = false;

        function showToast(message, type = 'success') {
            const toast = document.getElementById('toast');
            const msgEl = document.getElementById('toast-message');
            const iconEl = document.getElementById('toast-icon');
            if (!toast || !msgEl) return;
            msgEl.textContent = message;
            if (iconEl) {
                iconEl.setAttribute('data-lucide', type === 'error' ? 'alert-circle' : 'check-circle');
                iconEl.className = `w-5 h-5 ${type === 'error' ? 'text-red-400' : 'text-emerald-400'}`;
                lucide.createIcons();
            }
            toast.classList.remove('translate-y-20', 'opacity-0');
            setTimeout(() => {
                toast.classList.add('translate-y-20', 'opacity-0');
            }, 3200);
        }

        window.openModal = function(id) {
            const m = document.getElementById(id);
            if (m) {
                m.classList.remove('hidden');
                m.classList.add('flex');
                lucide.createIcons();
            }
        };

        window.closeModal = function(id) {
            const m = document.getElementById(id);
            if (m) {
                m.classList.add('hidden');
                m.classList.remove('flex');
            }
        };

        function setSyncIndicator(online, label) {
            const dot = document.getElementById('fb-sync-dot');
            const txt = document.getElementById('fb-sync-text');
            if (dot) dot.className = `w-2 h-2 rounded-full ${online ? 'bg-emerald-500' : 'bg-amber-500'}`;
            if (txt) txt.textContent = label;
        }

        function toCleanArray(val) {
            if (!val) return [];
            if (Array.isArray(val)) return val.filter(item => item !== null && item !== undefined);
            if (typeof val === 'object') {
                return Object.keys(val)
                    .sort((a, b) => Number(a) - Number(b))
                    .map(k => val[k])
                    .filter(item => item !== null && item !== undefined);
            }
            return [];
        }

        function normalizeDbStructure(raw) {
            const safe = raw && typeof raw === 'object' ? raw : {};
            const mergedSettings = { ...DEFAULT_SETTINGS, ...(safe.settings || {}) };
            if (!mergedSettings.logo && db.settings.logo && !hasInitialCloudLoad) {
                mergedSettings.logo = db.settings.logo;
            }
            return {
                settings: mergedSettings,
                areas: toCleanArray(safe.areas),
                tests: toCleanArray(safe.tests),
                profiles: toCleanArray(safe.profiles).map(p => ({
                    ...p,
                    testIds: toCleanArray(p.testIds)
                })),
                patients: toCleanArray(safe.patients),
                orders: toCleanArray(safe.orders).map(o => ({
                    ...o,
                    items: toCleanArray(o.items),
                    selectedProfileIds: toCleanArray(o.selectedProfileIds)
                }))
            };
        }

        function sanitizeForFirebase(obj) {
            return JSON.parse(JSON.stringify(obj, (_, v) => (v === undefined ? null : v)));
        }

        function createEmptyFreshDb() {
            return {
                settings: { ...DEFAULT_SETTINGS },
                areas: [],
                tests: [],
                profiles: [],
                patients: [],
                orders: []
            };
        }

        function saveLocalCache() {
            try {
                localStorage.setItem(STORAGE_KEY, JSON.stringify(db));
            } catch (e) {
                console.warn('localStorage lleno, se prioriza Firebase:', e);
            }
        }

        async function syncBranch(branchName) {
            saveLocalCache();
            if (!fbAuth.currentUser) {
                showToast('Inicia sesión para guardar en la nube', 'error');
                return false;
            }
            try {
                setSyncIndicator(true, 'Sincronizando...');
                const cleanPayload = sanitizeForFirebase(db[branchName]);
                await set(ref(fbDb, `${DB_PATH}/${branchName}`), cleanPayload);
                setSyncIndicator(true, 'Sincronizado en nube');
                return true;
            } catch (err) {
                console.error(`Error sincronizando ${branchName}:`, err);
                setSyncIndicator(false, 'Error de permisos/red');
                showToast(`Error al guardar ${branchName} en Firebase: ${err.code || err.message}`, 'error');
                return false;
            }
        }

        async function saveFullDB() {
            saveLocalCache();
            if (!fbAuth.currentUser) return false;
            try {
                setSyncIndicator(true, 'Guardando...');
                await set(ref(fbDb, DB_PATH), sanitizeForFirebase(db));
                setSyncIndicator(true, 'Sincronizado en nube');
                return true;
            } catch (err) {
                console.error('Error guardando base completa:', err);
                setSyncIndicator(false, 'Error de permisos/red');
                showToast(`Error Firebase: ${err.code || err.message}`, 'error');
                return false;
            }
        }

        function startFirebaseListener() {
            if (unsubscribeRealtime) unsubscribeRealtime();

            const dbRef = ref(fbDb, DB_PATH);
            unsubscribeRealtime = onValue(dbRef, async (snapshot) => {
                try {
                    if (snapshot.exists()) {
                        db = normalizeDbStructure(snapshot.val());
                        hasInitialCloudLoad = true;
                        saveLocalCache();
                    } else {
                        db = createEmptyFreshDb();
                        hasInitialCloudLoad = true;
                        saveLocalCache();
                        await set(dbRef, sanitizeForFirebase(db));
                    }
                    setSyncIndicator(true, 'En tiempo real');
                    applyLabBranding();
                    const anyModalOpen = document.querySelector('#modal-patient.flex, #modal-area.flex, #modal-test.flex, #modal-profile.flex, #modal-new-order.flex, #modal-results.flex');
                    if (!anyModalOpen) {
                        renderCurrentView();
                    }
                } catch (e) {
                    console.error('Error procesando datos de Firebase:', e);
                    setSyncIndicator(false, 'Error sync');
                }
            }, (error) => {
                console.error('Error de lectura Realtime Database:', error);
                setSyncIndicator(false, 'Sin permisos nube');
                showToast('Firebase rechazó la lectura (' + error.code + '). Revisa las reglas de Realtime Database.', 'error');
            });
        }

        async function authenticateWithTimeout(email, password) {
            const timeoutPromise = new Promise((_, reject) => {
                setTimeout(() => {
                    const timeoutErr = new Error('Tiempo de espera agotado al conectar con Firebase');
                    timeoutErr.code = 'auth/timeout';
                    reject(timeoutErr);
                }, 12000);
            });
            return Promise.race([
                signInWithEmailAndPassword(fbAuth, email, password),
                timeoutPromise
            ]);
        }

        document.getElementById('firebase-login-form').addEventListener('submit', async (e) => {
            e.preventDefault();
            const email = document.getElementById('fb-login-email').value.trim();
            const password = document.getElementById('fb-login-password').value;
            const errEl = document.getElementById('fb-login-error');
            const btn = document.getElementById('fb-login-btn');

            errEl.textContent = '';
            btn.disabled = true;
            btn.textContent = 'Ingresando...';

            try {
                const cred = await authenticateWithTimeout(email, password);
                if (cred && cred.user) {
                    document.getElementById('firebase-login-screen').classList.add('hidden');
                    document.getElementById('app').classList.remove('hidden');
                    startFirebaseListener();
                    lucide.createIcons();
                }
            } catch (err) {
                console.error('Firebase Auth error:', err);
                const code = err && err.code ? err.code : '';
                if (code === 'auth/invalid-credential' || code === 'auth/wrong-password' || code === 'auth/user-not-found' || code === 'auth/invalid-email') {
                    errEl.textContent = 'Correo o contraseña incorrectos.';
                } else if (code === 'auth/operation-not-allowed') {
                    errEl.textContent = 'Activa el proveedor Correo/Contraseña en Firebase Authentication.';
                } else if (code === 'auth/timeout') {
                    errEl.textContent = 'La conexión tardó demasiado. Revisa tu red o reintenta.';
                } else {
                    errEl.textContent = `Error al iniciar sesión (${code || 'red'}). Revisa tu conexión o Firebase.`;
                }
            } finally {
                btn.disabled = false;
                btn.textContent = 'Iniciar sesión';
            }
        });

        window.logoutFirebase = async function() {
            if (unsubscribeRealtime) {
                unsubscribeRealtime();
                unsubscribeRealtime = null;
            }
            await signOut(fbAuth);
        };

        onAuthStateChanged(fbAuth, (user) => {
            const loginScreen = document.getElementById('firebase-login-screen');
            const appEl = document.getElementById('app');
            if (user) {
                loginScreen.classList.add('hidden');
                appEl.classList.remove('hidden');
                startFirebaseListener();
            } else {
                if (unsubscribeRealtime) {
                    unsubscribeRealtime();
                    unsubscribeRealtime = null;
                }
                hasInitialCloudLoad = false;
                appEl.classList.add('hidden');
                loginScreen.classList.remove('hidden');
            }
            lucide.createIcons();
        });

        // =====================================================================
        // IDENTIDAD DEL LABORATORIO Y NAVEGACIÓN
        // =====================================================================
        function applyLabBranding() {
            document.getElementById('sidebar-lab-name').textContent = db.settings.name || 'Laboratorio Clínico';
            document.getElementById('sidebar-lab-subtitle').textContent = db.settings.subtitle || '';
            const logoContainer = document.getElementById('sidebar-logo-container');
            if (db.settings.logo) {
                logoContainer.innerHTML = `<img src="${db.settings.logo}" alt="Logo" class="w-full h-full object-contain bg-white p-0.5">`;
            } else {
                logoContainer.innerHTML = `<i data-lucide="flask-conical" class="w-6 h-6"></i>`;
            }
        }

        window.toggleSidebar = function() {
            const sidebar = document.getElementById('sidebar');
            const overlay = document.getElementById('mobile-overlay');
            sidebar.classList.toggle('-translate-x-full');
            overlay.classList.toggle('hidden');
        };

        function renderCurrentView() {
            const main = document.getElementById('main-content');
            if (!main) return;
            if (currentView === 'dashboard') renderDashboard(main);
            else if (currentView === 'patients') renderPatientsView(main);
            else if (currentView === 'orders') renderOrdersView(main);
            else if (currentView === 'catalog') renderCatalogView(main);
            else if (currentView === 'settings') renderSettingsView(main);
            lucide.createIcons();
        }

        window.navigateTo = function(view) {
            currentView = view;
            
            document.querySelectorAll('.nav-btn').forEach(btn => {
                if (btn.dataset.nav === view) {
                    btn.className = 'nav-btn w-full flex items-center gap-3 px-3 py-2.5 rounded-xl text-sm font-medium transition-colors bg-brand-600 text-white shadow-xs';
                } else {
                    btn.className = 'nav-btn w-full flex items-center gap-3 px-3 py-2.5 rounded-xl text-sm font-medium text-slate-300 hover:bg-slate-800 hover:text-white transition-colors';
                }
            });

            const sidebar = document.getElementById('sidebar');
            if (!sidebar.classList.contains('-translate-x-full') && window.innerWidth < 1024) {
                toggleSidebar();
            }

            const titles = {
                dashboard: 'Panel de Control',
                patients: 'Gestión de Pacientes',
                orders: 'Órdenes y Resultados',
                catalog: 'Catálogo Clínico (Pruebas, Áreas y Perfiles)',
                settings: 'Configuración e Identidad del Laboratorio'
            };
            document.getElementById('page-title').textContent = titles[view] || 'LIMS';
            renderCurrentView();
        };

        // =====================================================================
        // UTILIDADES CLÍNICAS
        // =====================================================================
        function calculateAge(dobString) {
            if (!dobString) return 'N/D';
            const dob = new Date(dobString);
            const today = new Date();
            let years = today.getFullYear() - dob.getFullYear();
            const m = today.getMonth() - dob.getMonth();
            if (m < 0 || (m === 0 && today.getDate() < dob.getDate())) {
                years--;
            }
            if (years < 1) {
                const months = (today.getFullYear() - dob.getFullYear()) * 12 + (today.getMonth() - dob.getMonth());
                return `${Math.max(0, months)} meses`;
            }
            return `${years} años`;
        }

        function formatSexLabel(sex) {
            return sex === 'M' ? 'Masculino' : 'Femenino';
        }

        window.updateCalculatedAge = function() {
            const dob = document.getElementById('patient-dob').value;
            document.getElementById('patient-age-display').value = calculateAge(dob);
        };

        function getOutOfRangeArrowHtml(status, compact = false) {
            if (status === 'high') {
                return `<span title="Valor por encima del rango de referencia" class="inline-flex items-center gap-0.5 ${compact ? 'text-[11px] px-1.5 py-0.5' : 'text-xs px-2 py-0.5'} rounded-md font-bold bg-red-100 text-red-700 border border-red-200 align-middle ml-1">↑ Alto</span>`;
            }
            if (status === 'low') {
                return `<span title="Valor por debajo del rango de referencia" class="inline-flex items-center gap-0.5 ${compact ? 'text-[11px] px-1.5 py-0.5' : 'text-xs px-2 py-0.5'} rounded-md font-bold bg-amber-100 text-amber-800 border border-amber-200 align-middle ml-1">↓ Bajo</span>`;
            }
            return '';
        }

        function updateLiveResultIndicator(inputEl) {
            const idx = parseInt(inputEl.dataset.resIdx, 10);
            const ord = db.orders.find(o => o.id === activeOrderIdForResults);
            if (!ord || !ord.items[idx]) return;
            const pat = db.patients.find(p => p.id === ord.patientId) || { sex: 'M' };
            const test = db.tests.find(t => t.id === ord.items[idx].testId);
            const indicatorEl = document.getElementById(`res-arrow-indicator-${idx}`);
            if (!indicatorEl || !test) return;
            const ev = evaluateResultStatus(test, inputEl.value, pat.sex);
            indicatorEl.innerHTML = getOutOfRangeArrowHtml(ev.status, false);
        }

        function evaluateResultStatus(test, rawValue, patientSex) {
            if (!rawValue || rawValue.toString().trim() === '') return { status: 'empty', label: '', refString: getReferenceString(test, patientSex) };
            
            const refString = getReferenceString(test, patientSex);
            if (test.refType === 'text') {
                return { status: 'normal', label: 'Cualitativo', refString };
            }

            const num = parseFloat(rawValue.toString().replace(',', '.'));
            if (isNaN(num)) {
                return { status: 'normal', label: 'Texto', refString };
            }

            let min = null, max = null;
            if (test.refType === 'numeric_general') {
                min = test.min !== undefined && test.min !== '' && test.min !== null ? parseFloat(test.min) : null;
                max = test.max !== undefined && test.max !== '' && test.max !== null ? parseFloat(test.max) : null;
            } else if (test.refType === 'numeric_sex') {
                if (patientSex === 'M') {
                    min = test.minM !== undefined && test.minM !== '' && test.minM !== null ? parseFloat(test.minM) : null;
                    max = test.maxM !== undefined && test.maxM !== '' && test.maxM !== null ? parseFloat(test.maxM) : null;
                } else {
                    min = test.minF !== undefined && test.minF !== '' && test.minF !== null ? parseFloat(test.minF) : null;
                    max = test.maxF !== undefined && test.maxF !== '' && test.maxF !== null ? parseFloat(test.maxF) : null;
                }
            }

            if (min !== null && num < min) return { status: 'low', label: 'BAJO ↓', refString };
            if (max !== null && num > max) return { status: 'high', label: 'ALTO ↑', refString };
            return { status: 'normal', label: 'Normal', refString };
        }

        function getReferenceString(test, patientSex = 'M') {
            if (test.refType === 'text') {
                return test.refText || 'Ver criterio clínico';
            }
            let rangeStr = '';
            if (test.refType === 'numeric_general') {
                if (test.min !== undefined && test.max !== undefined && test.min !== '' && test.max !== '' && test.min !== null && test.max !== null) {
                    rangeStr = `${test.min} - ${test.max}`;
                }
            } else if (test.refType === 'numeric_sex') {
                if (patientSex === 'M') {
                    rangeStr = `H: ${test.minM} - ${test.maxM}`;
                } else {
                    rangeStr = `M: ${test.minF} - ${test.maxF}`;
                }
            }
            if (test.refText) {
                return rangeStr ? `${rangeStr} (${test.refText})` : test.refText;
            }
            return rangeStr || '-';
        }

        function formatDate(isoStr) {
            const d = new Date(isoStr);
            return d.toLocaleDateString('es-BO', { day: '2-digit', month: '2-digit', year: 'numeric', hour: '2-digit', minute: '2-digit' });
        }

        // =====================================================================
        // VISTA 1: PANEL DE CONTROL
        // =====================================================================
        function renderDashboard(container) {
            const totalPatients = db.patients.length;
            const pendingOrders = db.orders.filter(o => o.status === 'pending').length;
            const validatedOrders = db.orders.filter(o => o.status === 'validated').length;
            const totalTests = db.tests.length;

            const recentOrders = [...db.orders].sort((a, b) => new Date(b.createdAt) - new Date(a.createdAt)).slice(0, 6);

            container.innerHTML = `
                <div class="space-y-6 max-w-7xl mx-auto">
                    <div class="bg-gradient-to-r from-slate-900 via-brand-900 to-brand-800 rounded-2xl p-6 text-white shadow-md flex flex-col md:flex-row md:items-center justify-between gap-4">
                        <div class="flex items-center gap-4">
                            ${db.settings.logo ? `<img src="${db.settings.logo}" alt="Logo" class="w-14 h-14 rounded-xl bg-white p-1 object-contain shrink-0 shadow">` : ''}
                            <div>
                                <span class="inline-block text-xs font-semibold uppercase tracking-wider bg-white/10 text-brand-200 px-2.5 py-1 rounded-full mb-2">Base Nueva Activa • ${DB_PATH}</span>
                                <h3 class="text-xl sm:text-2xl font-bold">${db.settings.name}</h3>
                                <p class="text-sm text-slate-300 mt-1">${db.settings.subtitle}</p>
                            </div>
                        </div>
                        <div class="flex flex-wrap gap-2.5">
                            <button onclick="openNewOrderModal()" class="bg-brand-500 hover:bg-brand-400 text-white font-semibold text-sm px-4 py-2.5 rounded-xl shadow flex items-center gap-2 transition-colors">
                                <i data-lucide="file-plus-2" class="w-4 h-4"></i> Nueva Orden
                            </button>
                            <button onclick="openPatientModal()" class="bg-white/10 hover:bg-white/20 text-white font-medium text-sm px-4 py-2.5 rounded-xl flex items-center gap-2 transition-colors">
                                <i data-lucide="user-plus" class="w-4 h-4"></i> Registrar Paciente
                            </button>
                        </div>
                    </div>

                    <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-4">
                        <div onclick="navigateTo('patients')" class="cursor-pointer bg-white p-5 rounded-2xl border border-slate-200 shadow-xs hover:border-brand-300 transition-all">
                            <div class="flex items-center justify-between">
                                <span class="text-xs font-semibold uppercase text-slate-500">Total Pacientes</span>
                                <div class="w-9 h-9 rounded-xl bg-blue-50 text-blue-600 flex items-center justify-center">
                                    <i data-lucide="users" class="w-5 h-5"></i>
                                </div>
                            </div>
                            <p class="text-3xl font-bold text-slate-800 mt-3">${totalPatients}</p>
                            <p class="text-xs text-slate-500 mt-1">Sincronizado en tiempo real</p>
                        </div>

                        <div onclick="navigateTo('orders')" class="cursor-pointer bg-white p-5 rounded-2xl border border-slate-200 shadow-xs hover:border-amber-300 transition-all">
                            <div class="flex items-center justify-between">
                                <span class="text-xs font-semibold uppercase text-slate-500">Órdenes Pendientes</span>
                                <div class="w-9 h-9 rounded-xl bg-amber-50 text-amber-600 flex items-center justify-center">
                                    <i data-lucide="clock" class="w-5 h-5"></i>
                                </div>
                            </div>
                            <p class="text-3xl font-bold text-amber-600 mt-3">${pendingOrders}</p>
                            <p class="text-xs text-slate-500 mt-1">En proceso analítico</p>
                        </div>

                        <div onclick="navigateTo('orders')" class="cursor-pointer bg-white p-5 rounded-2xl border border-slate-200 shadow-xs hover:border-emerald-300 transition-all">
                            <div class="flex items-center justify-between">
                                <span class="text-xs font-semibold uppercase text-slate-500">Resultados Validados</span>
                                <div class="w-9 h-9 rounded-xl bg-emerald-50 text-emerald-600 flex items-center justify-center">
                                    <i data-lucide="check-circle-2" class="w-5 h-5"></i>
                                </div>
                            </div>
                            <p class="text-3xl font-bold text-emerald-600 mt-3">${validatedOrders}</p>
                            <p class="text-xs text-slate-500 mt-1">Listos para PDF e impresión</p>
                        </div>

                        <div onclick="navigateTo('catalog')" class="cursor-pointer bg-white p-5 rounded-2xl border border-slate-200 shadow-xs hover:border-purple-300 transition-all">
                            <div class="flex items-center justify-between">
                                <span class="text-xs font-semibold uppercase text-slate-500">Pruebas y Perfiles</span>
                                <div class="w-9 h-9 rounded-xl bg-purple-50 text-purple-600 flex items-center justify-center">
                                    <i data-lucide="flask-conical" class="w-5 h-5"></i>
                                </div>
                            </div>
                            <p class="text-3xl font-bold text-slate-800 mt-3">${totalTests}</p>
                            <p class="text-xs text-slate-500 mt-1">${db.areas.length} áreas • ${db.profiles.length} perfiles</p>
                        </div>
                    </div>

                    <div class="bg-white rounded-2xl border border-slate-200 shadow-xs overflow-hidden">
                        <div class="px-6 py-4 border-b border-slate-200 flex items-center justify-between">
                            <h4 class="font-bold text-slate-800">Órdenes Recientes</h4>
                            <button onclick="navigateTo('orders')" class="text-xs font-semibold text-brand-600 hover:text-brand-700">Ver todas &rarr;</button>
                        </div>
                        <div class="overflow-x-auto">
                            <table class="w-full text-left border-collapse">
                                <thead>
                                    <tr class="bg-slate-50 text-slate-500 text-xs uppercase border-b border-slate-200">
                                        <th class="py-3 px-6 font-semibold">N° Orden</th>
                                        <th class="py-3 px-6 font-semibold">Paciente</th>
                                        <th class="py-3 px-6 font-semibold">Fecha</th>
                                        <th class="py-3 px-6 font-semibold">Estado</th>
                                        <th class="py-3 px-6 font-semibold text-right">Acciones</th>
                                    </tr>
                                </thead>
                                <tbody class="divide-y divide-slate-100 text-sm">
                                    ${recentOrders.length === 0 ? `<tr><td colspan="5" class="py-8 text-center text-slate-400">No hay órdenes registradas aún.</td></tr>` : 
                                    recentOrders.map(ord => {
                                        const pat = db.patients.find(p => p.id === ord.patientId) || { name: 'Paciente Eliminado', ci: '-' };
                                        const isVal = ord.status === 'validated';
                                        return `
                                            <tr class="hover:bg-slate-50/80 transition-colors">
                                                <td class="py-3.5 px-6 font-mono font-semibold text-slate-800">${ord.id}</td>
                                                <td class="py-3.5 px-6">
                                                    <div class="font-medium text-slate-800">${pat.name}</div>
                                                    <div class="text-xs text-slate-400">CI: ${pat.ci} • ${ord.items.length} pruebas</div>
                                                </td>
                                                <td class="py-3.5 px-6 text-slate-600 text-xs">${formatDate(ord.createdAt)}</td>
                                                <td class="py-3.5 px-6">
                                                    ${isVal 
                                                        ? `<span class="inline-flex items-center gap-1 px-2.5 py-0.5 rounded-full text-xs font-semibold bg-emerald-100 text-emerald-800"><span class="w-1.5 h-1.5 rounded-full bg-emerald-600"></span> Validado</span>`
                                                        : `<span class="inline-flex items-center gap-1 px-2.5 py-0.5 rounded-full text-xs font-semibold bg-amber-100 text-amber-800"><span class="w-1.5 h-1.5 rounded-full bg-amber-600"></span> Pendiente</span>`
                                                    }
                                                </td>
                                                <td class="py-3.5 px-6 text-right space-x-2 whitespace-nowrap">
                                                    <button onclick="openResultsModal('${ord.id}')" class="inline-flex items-center gap-1 px-2.5 py-1.5 text-xs font-medium bg-brand-50 text-brand-700 hover:bg-brand-100 rounded-lg">
                                                        <i data-lucide="edit-3" class="w-3.5 h-3.5"></i> Resultados
                                                    </button>
                                                    <button onclick="openReportModal('${ord.id}')" class="inline-flex items-center gap-1 px-2.5 py-1.5 text-xs font-medium bg-slate-100 text-slate-700 hover:bg-slate-200 rounded-lg">
                                                        <i data-lucide="file-text" class="w-3.5 h-3.5"></i> Informe
                                                    </button>
                                                </td>
                                            </tr>
                                        `;
                                    }).join('')}
                                </tbody>
                            </table>
                        </div>
                    </div>
                </div>
            `;
        }

        // =====================================================================
        // VISTA 2: PACIENTES
        // =====================================================================
        window.handlePatientSearch = function(val) {
            patientSearchQuery = val;
            renderPatientsView(document.getElementById('main-content'));
            lucide.createIcons();
        };

        function renderPatientsView(container) {
            const filtered = db.patients.filter(p => 
                p.name.toLowerCase().includes(patientSearchQuery.toLowerCase()) ||
                p.ci.toLowerCase().includes(patientSearchQuery.toLowerCase()) ||
                (p.phone && p.phone.includes(patientSearchQuery)) ||
                (p.address && p.address.toLowerCase().includes(patientSearchQuery.toLowerCase()))
            );

            container.innerHTML = `
                <div class="space-y-5 max-w-7xl mx-auto">
                    <div class="bg-white p-4 rounded-2xl border border-slate-200 shadow-xs flex flex-col sm:flex-row sm:items-center justify-between gap-3">
                        <div class="relative flex-1 max-w-md">
                            <i data-lucide="search" class="w-4 h-4 text-slate-400 absolute left-3.5 top-1/2 -translate-y-1/2"></i>
                            <input type="text" value="${patientSearchQuery}" oninput="handlePatientSearch(this.value)" placeholder="Buscar por nombre, CI, celular o domicilio..." class="w-full pl-10 pr-4 py-2 border border-slate-300 rounded-xl text-sm focus:ring-2 focus:ring-brand-500 outline-none">
                        </div>
                        <button onclick="openPatientModal()" class="inline-flex items-center justify-center gap-2 bg-brand-600 hover:bg-brand-700 text-white text-sm font-medium px-4 py-2 rounded-xl shadow-xs">
                            <i data-lucide="user-plus" class="w-4 h-4"></i> Registrar Paciente
                        </button>
                    </div>

                    <div class="bg-white rounded-2xl border border-slate-200 shadow-xs overflow-hidden">
                        <div class="overflow-x-auto">
                            <table class="w-full text-left border-collapse">
                                <thead>
                                    <tr class="bg-slate-50 text-slate-500 text-xs uppercase border-b border-slate-200">
                                        <th class="py-3.5 px-6 font-semibold">Paciente</th>
                                        <th class="py-3.5 px-6 font-semibold">CI / Documento</th>
                                        <th class="py-3.5 px-6 font-semibold">Edad</th>
                                        <th class="py-3.5 px-6 font-semibold">Sexo</th>
                                        <th class="py-3.5 px-6 font-semibold">Celular / Residencia</th>
                                        <th class="py-3.5 px-6 font-semibold text-right">Acciones</th>
                                    </tr>
                                </thead>
                                <tbody class="divide-y divide-slate-100 text-sm">
                                    ${filtered.length === 0 ? `<tr><td colspan="6" class="py-10 text-center text-slate-400">No se encontraron pacientes.</td></tr>` :
                                    filtered.map(p => `
                                        <tr class="hover:bg-slate-50/80 transition-colors">
                                            <td class="py-3.5 px-6">
                                                <div class="font-semibold text-slate-800">${p.name}</div>
                                                <div class="text-xs text-slate-400">Médico: ${p.doctor || 'Particular'}</div>
                                            </td>
                                            <td class="py-3.5 px-6 font-mono text-xs text-slate-600">${p.ci}</td>
                                            <td class="py-3.5 px-6 text-slate-700 text-xs font-medium">${calculateAge(p.dob)}</td>
                                            <td class="py-3.5 px-6">
                                                <span class="px-2 py-0.5 text-[11px] font-semibold rounded ${p.sex === 'M' ? 'bg-blue-50 text-blue-700' : 'bg-pink-50 text-pink-700'}">${formatSexLabel(p.sex)}</span>
                                            </td>
                                            <td class="py-3.5 px-6 text-xs text-slate-600">
                                                <div class="font-mono">${p.phone || '-'}</div>
                                                <div class="text-slate-400">${p.address || '-'}</div>
                                            </td>
                                            <td class="py-3.5 px-6 text-right space-x-1 whitespace-nowrap">
                                                <button onclick="openNewOrderModal('${p.id}')" title="Nueva Orden" class="p-2 text-brand-600 hover:bg-brand-50 rounded-lg transition-colors">
                                                    <i data-lucide="file-plus-2" class="w-4 h-4"></i>
                                                </button>
                                                <button onclick="openPatientModal('${p.id}')" title="Editar" class="p-2 text-slate-600 hover:bg-slate-100 rounded-lg transition-colors">
                                                    <i data-lucide="pencil" class="w-4 h-4"></i>
                                                </button>
                                                <button onclick="deletePatient('${p.id}')" title="Eliminar" class="p-2 text-red-600 hover:bg-red-50 rounded-lg transition-colors">
                                                    <i data-lucide="trash-2" class="w-4 h-4"></i>
                                                </button>
                                            </td>
                                        </tr>
                                    `).join('')}
                                </tbody>
                            </table>
                        </div>
                    </div>
                </div>
            `;
        }

        window.openPatientModal = function(patientId = null) {
            const form = document.getElementById('form-patient');
            form.reset();
            document.getElementById('patient-id').value = '';
            document.getElementById('patient-age-display').value = '';

            if (patientId) {
                const p = db.patients.find(item => item.id === patientId);
                if (p) {
                    document.getElementById('modal-patient-title').textContent = 'Editar Datos del Paciente';
                    document.getElementById('patient-id').value = p.id;
                    document.getElementById('patient-name').value = p.name;
                    document.getElementById('patient-ci').value = p.ci;
                    document.getElementById('patient-sex').value = p.sex;
                    document.getElementById('patient-dob').value = p.dob;
                    document.getElementById('patient-age-display').value = calculateAge(p.dob);
                    document.getElementById('patient-phone').value = p.phone || '';
                    document.getElementById('patient-email').value = p.email || '';
                    document.getElementById('patient-address').value = p.address || '';
                    document.getElementById('patient-doctor').value = p.doctor || '';
                }
            } else {
                document.getElementById('modal-patient-title').textContent = 'Registrar Nuevo Paciente';
            }
            openModal('modal-patient');
        };

        window.savePatient = async function(e) {
            e.preventDefault();
            const id = document.getElementById('patient-id').value;
            const payload = {
                id: id || ('pat_' + Date.now()),
                name: document.getElementById('patient-name').value.trim(),
                ci: document.getElementById('patient-ci').value.trim(),
                sex: document.getElementById('patient-sex').value,
                dob: document.getElementById('patient-dob').value,
                phone: document.getElementById('patient-phone').value.trim(),
                email: document.getElementById('patient-email').value.trim(),
                address: document.getElementById('patient-address').value.trim(),
                doctor: document.getElementById('patient-doctor').value.trim()
            };

            if (id) {
                const idx = db.patients.findIndex(p => p.id === id);
                if (idx !== -1) db.patients[idx] = payload;
            } else {
                db.patients.push(payload);
            }

            const ok = await syncBranch('patients');
            closeModal('modal-patient');
            renderCurrentView();
            if (ok) showToast(id ? 'Paciente actualizado en Firebase' : 'Paciente guardado en Firebase');
        };

        window.deletePatient = async function(id) {
            if (!confirm('¿Eliminar este paciente?')) return;
            db.patients = db.patients.filter(p => p.id !== id);
            const ok = await syncBranch('patients');
            renderCurrentView();
            if (ok) showToast('Paciente eliminado');
        };

        // =====================================================================
        // VISTA 3: ÓRDENES Y RESULTADOS
        // =====================================================================
        window.setOrderFilter = function(status) {
            orderFilterStatus = status;
            renderOrdersView(document.getElementById('main-content'));
            lucide.createIcons();
        };

        function renderOrdersView(container) {
            const list = [...db.orders]
                .sort((a, b) => new Date(b.createdAt) - new Date(a.createdAt))
                .filter(o => orderFilterStatus === 'all' || o.status === orderFilterStatus);

            container.innerHTML = `
                <div class="space-y-5 max-w-7xl mx-auto">
                    <div class="bg-white p-4 rounded-2xl border border-slate-200 shadow-xs flex flex-wrap items-center justify-between gap-3">
                        <div class="flex flex-wrap gap-2">
                            <button onclick="setOrderFilter('all')" class="px-3.5 py-1.5 rounded-xl text-xs font-semibold ${orderFilterStatus === 'all' ? 'bg-slate-900 text-white' : 'bg-slate-100 text-slate-600 hover:bg-slate-200'}">Todas (${db.orders.length})</button>
                            <button onclick="setOrderFilter('pending')" class="px-3.5 py-1.5 rounded-xl text-xs font-semibold ${orderFilterStatus === 'pending' ? 'bg-amber-600 text-white' : 'bg-amber-50 text-amber-800 hover:bg-amber-100'}">Pendientes (${db.orders.filter(o => o.status === 'pending').length})</button>
                            <button onclick="setOrderFilter('validated')" class="px-3.5 py-1.5 rounded-xl text-xs font-semibold ${orderFilterStatus === 'validated' ? 'bg-emerald-600 text-white' : 'bg-emerald-50 text-emerald-800 hover:bg-emerald-100'}">Validadas (${db.orders.filter(o => o.status === 'validated').length})</button>
                        </div>
                        <button onclick="openNewOrderModal()" class="inline-flex items-center gap-2 bg-brand-600 hover:bg-brand-700 text-white text-sm font-medium px-4 py-2 rounded-xl shadow-xs">
                            <i data-lucide="plus-circle" class="w-4 h-4"></i> Nueva Orden
                        </button>
                    </div>

                    <div class="bg-white rounded-2xl border border-slate-200 shadow-xs overflow-hidden">
                        <div class="overflow-x-auto">
                            <table class="w-full text-left border-collapse">
                                <thead>
                                    <tr class="bg-slate-50 text-slate-500 text-xs uppercase border-b border-slate-200">
                                        <th class="py-3.5 px-6 font-semibold">N° Orden</th>
                                        <th class="py-3.5 px-6 font-semibold">Paciente</th>
                                        <th class="py-3.5 px-6 font-semibold">Médico</th>
                                        <th class="py-3.5 px-6 font-semibold">Fecha</th>
                                        <th class="py-3.5 px-6 font-semibold">Estado</th>
                                        <th class="py-3.5 px-6 font-semibold text-right">Total</th>
                                        <th class="py-3.5 px-6 font-semibold text-right">Acciones</th>
                                    </tr>
                                </thead>
                                <tbody class="divide-y divide-slate-100 text-sm">
                                    ${list.length === 0 ? `<tr><td colspan="7" class="py-10 text-center text-slate-400">No hay órdenes en este filtro.</td></tr>` :
                                    list.map(ord => {
                                        const pat = db.patients.find(p => p.id === ord.patientId) || { name: 'Paciente Eliminado', ci: '-', sex: 'M', dob: '' };
                                        const isVal = ord.status === 'validated';
                                        const phoneVal = ord.phone || pat.phone || '-';
                                        const addrVal = ord.address || pat.address || '';
                                        return `
                                            <tr class="hover:bg-slate-50/80 transition-colors">
                                                <td class="py-3.5 px-6 font-mono font-semibold text-slate-800">${ord.id}</td>
                                                <td class="py-3.5 px-6">
                                                    <div class="font-medium text-slate-800">${pat.name}</div>
                                                    <div class="text-xs text-slate-500">CI: ${pat.ci} • ${calculateAge(pat.dob)} • ${formatSexLabel(pat.sex)} • ${ord.items.length} pruebas</div>
                                                    <div class="text-[11px] text-slate-400">Cel: ${phoneVal}${addrVal ? ` • ${addrVal}` : ''}</div>
                                                </td>
                                                <td class="py-3.5 px-6 text-xs text-slate-600">${ord.doctor || 'Particular'}</td>
                                                <td class="py-3.5 px-6 text-xs text-slate-600">${formatDate(ord.createdAt)}</td>
                                                <td class="py-3.5 px-6">
                                                    ${isVal 
                                                        ? `<span class="inline-flex items-center gap-1 px-2.5 py-0.5 rounded-full text-xs font-semibold bg-emerald-100 text-emerald-800"><span class="w-1.5 h-1.5 rounded-full bg-emerald-600"></span> Validado</span>`
                                                        : `<span class="inline-flex items-center gap-1 px-2.5 py-0.5 rounded-full text-xs font-semibold bg-amber-100 text-amber-800"><span class="w-1.5 h-1.5 rounded-full bg-amber-600"></span> Pendiente</span>`
                                                    }
                                                </td>
                                                <td class="py-3.5 px-6 text-right font-mono font-semibold text-slate-700">${db.settings.currency} ${Number(ord.total || 0).toFixed(2)}</td>
                                                <td class="py-3.5 px-6 text-right space-x-1.5 whitespace-nowrap">
                                                    <button onclick="openResultsModal('${ord.id}')" class="inline-flex items-center gap-1 px-2.5 py-1.5 text-xs font-medium bg-brand-50 text-brand-700 hover:bg-brand-100 rounded-lg">
                                                        <i data-lucide="edit-3" class="w-3.5 h-3.5"></i> Resultados
                                                    </button>
                                                    <button onclick="openReportModal('${ord.id}')" class="inline-flex items-center gap-1 px-2.5 py-1.5 text-xs font-medium bg-slate-100 text-slate-700 hover:bg-slate-200 rounded-lg">
                                                        <i data-lucide="file-text" class="w-3.5 h-3.5"></i> Informe
                                                    </button>
                                                    <button onclick="deleteOrder('${ord.id}')" title="Eliminar orden" class="p-1.5 text-red-600 hover:bg-red-50 rounded-lg">
                                                        <i data-lucide="trash-2" class="w-4 h-4"></i>
                                                    </button>
                                                </td>
                                            </tr>
                                        `;
                                    }).join('')}
                                </tbody>
                            </table>
                        </div>
                    </div>
                </div>
            `;
        }

        window.openNewOrderModal = function(preselectedPatientId = null) {
            const patSelect = document.getElementById('order-patient-id');
            patSelect.innerHTML = db.patients.length
                ? db.patients.map(p => `<option value="${p.id}">${p.name} (CI: ${p.ci})</option>`).join('')
                : `<option value="">Sin pacientes registrados</option>`;

            if (preselectedPatientId) {
                patSelect.value = preselectedPatientId;
            }
            onOrderPatientChange();

            document.getElementById('order-profiles-list').innerHTML = db.profiles.map(prf => `
                <label class="flex items-center justify-between gap-2 p-2 rounded-lg bg-white border border-slate-200 cursor-pointer hover:border-brand-300 text-xs">
                    <span class="flex items-center gap-2">
                        <input type="checkbox" class="order-prf-cb rounded text-brand-600" value="${prf.id}" onchange="recalculateOrderSummary()">
                        <span class="font-semibold text-slate-800">${prf.name}</span>
                    </span>
                    <span class="font-mono text-slate-600">${db.settings.currency} ${Number(prf.price || 0).toFixed(2)}</span>
                </label>
            `).join('') || `<p class="text-xs text-slate-400">No hay perfiles configurados.</p>`;

            document.getElementById('order-test-filter').value = '';
            renderOrderTestsList('');
            recalculateOrderSummary();
            openModal('modal-new-order');
        };

        window.onOrderPatientChange = function() {
            const patId = document.getElementById('order-patient-id').value;
            const pat = db.patients.find(p => p.id === patId);
            if (pat) {
                document.getElementById('order-doctor').value = pat.doctor || '';
                document.getElementById('order-phone').value = pat.phone || '';
                document.getElementById('order-address').value = pat.address || '';
                document.getElementById('order-pat-age').textContent = calculateAge(pat.dob);
                document.getElementById('order-pat-sex').textContent = formatSexLabel(pat.sex);
                document.getElementById('order-pat-phone-preview').textContent = pat.phone || '-';
                document.getElementById('order-pat-address-preview').textContent = pat.address || '-';
            } else {
                document.getElementById('order-doctor').value = '';
                document.getElementById('order-phone').value = '';
                document.getElementById('order-address').value = '';
                document.getElementById('order-pat-age').textContent = '-';
                document.getElementById('order-pat-sex').textContent = '-';
                document.getElementById('order-pat-phone-preview').textContent = '-';
                document.getElementById('order-pat-address-preview').textContent = '-';
            }
        };

        window.filterOrderTests = function() {
            const q = document.getElementById('order-test-filter').value.toLowerCase();
            const checkedIds = new Set([...document.querySelectorAll('.order-test-cb:checked')].map(el => el.value));
            renderOrderTestsList(q, checkedIds);
        };

        function renderOrderTestsList(query = '', checkedIds = new Set()) {
            const filtered = db.tests.filter(t => t.name.toLowerCase().includes(query) || t.code.toLowerCase().includes(query));
            document.getElementById('order-tests-list').innerHTML = filtered.map(t => `
                <label class="flex items-center justify-between gap-2 p-2 rounded-lg bg-white border border-slate-200 cursor-pointer hover:border-brand-300 text-xs">
                    <span class="flex items-center gap-2">
                        <input type="checkbox" class="order-test-cb rounded text-brand-600" value="${t.id}" ${checkedIds.has(t.id) ? 'checked' : ''} onchange="recalculateOrderSummary()">
                        <span class="font-medium text-slate-800">${t.name}</span>
                    </span>
                    <span class="font-mono text-slate-600">${db.settings.currency} ${Number(t.price || 0).toFixed(2)}</span>
                </label>
            `).join('') || `<p class="text-xs text-slate-400">No hay pruebas coincidentes.</p>`;
        }

        window.recalculateOrderSummary = function() {
            const selectedProfiles = [...document.querySelectorAll('.order-prf-cb:checked')].map(cb => db.profiles.find(p => p.id === cb.value)).filter(Boolean);
            const selectedTests = [...document.querySelectorAll('.order-test-cb:checked')].map(cb => db.tests.find(t => t.id === cb.value)).filter(Boolean);

            const testIdsSet = new Set(selectedTests.map(t => t.id));
            let total = selectedTests.reduce((acc, t) => acc + (parseFloat(t.price) || 0), 0);

            selectedProfiles.forEach(prf => {
                total += (parseFloat(prf.price) || 0);
                (prf.testIds || []).forEach(tid => testIdsSet.add(tid));
            });

            document.getElementById('order-selected-count').textContent = testIdsSet.size;
            const names = [...testIdsSet].map(tid => (db.tests.find(t => t.id === tid) || {}).name).filter(Boolean);
            document.getElementById('order-selected-summary').textContent = names.length ? names.join(', ') : 'Ninguna seleccionada aún';
            document.getElementById('order-total-price').textContent = `${db.settings.currency} ${total.toFixed(2)}`;
        };

        window.createOrder = async function(e) {
            e.preventDefault();
            const patientId = document.getElementById('order-patient-id').value;
            if (!patientId) {
                showToast('Selecciona un paciente primero', 'error');
                return;
            }
            const selectedProfiles = [...document.querySelectorAll('.order-prf-cb:checked')].map(cb => db.profiles.find(p => p.id === cb.value)).filter(Boolean);
            const selectedTests = [...document.querySelectorAll('.order-test-cb:checked')].map(cb => db.tests.find(t => t.id === cb.value)).filter(Boolean);

            const testIdsSet = new Set(selectedTests.map(t => t.id));
            let total = selectedTests.reduce((acc, t) => acc + (parseFloat(t.price) || 0), 0);
            selectedProfiles.forEach(prf => {
                total += (parseFloat(prf.price) || 0);
                (prf.testIds || []).forEach(tid => testIdsSet.add(tid));
            });

            if (testIdsSet.size === 0) {
                showToast('Selecciona al menos una prueba o perfil', 'error');
                return;
            }

            const phoneVal = document.getElementById('order-phone').value.trim();
            const addressVal = document.getElementById('order-address').value.trim();

            const pat = db.patients.find(p => p.id === patientId);
            if (pat) {
                if (phoneVal) pat.phone = phoneVal;
                if (addressVal) pat.address = addressVal;
            }

            const nextNum = 1001 + db.orders.length;
            const newOrder = {
                id: `ORD-${nextNum}-${Math.floor(10 + Math.random() * 89)}`,
                patientId,
                doctor: document.getElementById('order-doctor').value.trim() || 'Particular',
                phone: phoneVal,
                address: addressVal,
                createdAt: new Date().toISOString(),
                status: 'pending',
                total,
                selectedProfileIds: selectedProfiles.map(p => p.id),
                items: [...testIdsSet].map(testId => {
                    const testObj = db.tests.find(t => t.id === testId);
                    return {
                        testId,
                        value: '',
                        method: (testObj && testObj.method) ? testObj.method : '',
                        notes: ''
                    };
                })
            };

            db.orders.push(newOrder);
            await syncBranch('patients');
            const ok = await syncBranch('orders');
            closeModal('modal-new-order');
            renderCurrentView();
            if (ok) showToast(`Orden ${newOrder.id} guardada en Firebase`);
        };

        window.deleteOrder = async function(orderId) {
            if (!confirm(`¿Eliminar la orden ${orderId}?`)) return;
            db.orders = db.orders.filter(o => o.id !== orderId);
            const ok = await syncBranch('orders');
            renderCurrentView();
            if (ok) showToast('Orden eliminada');
        };

        window.openResultsModal = function(orderId) {
            const ord = db.orders.find(o => o.id === orderId);
            if (!ord) return;
            activeOrderIdForResults = orderId;
            const pat = db.patients.find(p => p.id === ord.patientId) || { name: 'Paciente', sex: 'M', dob: '', phone: '', address: '' };
            const phoneVal = ord.phone || pat.phone || '-';
            const addrVal = ord.address || pat.address || '-';

            document.getElementById('results-modal-subtitle').textContent = `Orden ${ord.id} • ${pat.name} • Edad: ${calculateAge(pat.dob)} • Sexo: ${formatSexLabel(pat.sex)} • Cel: ${phoneVal} • Domicilio: ${addrVal}`;
            document.getElementById('results-validate-checkbox').checked = ord.status === 'validated';

            document.getElementById('results-modal-body').innerHTML = ord.items.map((item, idx) => {
                const test = db.tests.find(t => t.id === item.testId) || { name: item.testId, unit: '', refType: 'text', method: '' };
                const area = db.areas.find(a => a.id === test.areaId);
                const evalRes = evaluateResultStatus(test, item.value, pat.sex);
                const effectiveMethod = (item.method !== undefined && item.method !== null && item.method !== '')
                    ? item.method
                    : (test.method || '');

                return `
                    <div class="p-4 rounded-xl border border-slate-200 bg-slate-50/60 space-y-2.5">
                        <div class="flex flex-wrap items-center justify-between gap-2">
                            <div>
                                <span class="text-xs font-mono font-bold text-brand-700">${test.code || ''}</span>
                                <span class="font-bold text-slate-800 ml-1">${test.name}</span>
                                ${area ? `<span class="ml-2 text-[11px] px-2 py-0.5 rounded bg-slate-200 text-slate-700">${area.name}</span>` : ''}
                            </div>
                            <span class="text-xs text-slate-500">Ref: <strong class="font-mono">${evalRes.refString}</strong> ${test.unit ? `(${test.unit})` : ''}</span>
                        </div>
                        <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-3">
                            <div>
                                <div class="flex items-center justify-between mb-1">
                                    <label class="block text-[11px] font-semibold text-slate-600 uppercase">Resultado ${test.unit ? `(${test.unit})` : ''}</label>
                                    <span id="res-arrow-indicator-${idx}">${getOutOfRangeArrowHtml(evalRes.status, false)}</span>
                                </div>
                                <input type="text" data-res-idx="${idx}" value="${item.value || ''}" oninput="updateLiveResultIndicator(this)" class="res-value-input w-full px-3 py-1.5 border border-slate-300 rounded-lg text-sm bg-white font-mono">
                            </div>
                            <div>
                                <label class="block text-[11px] font-semibold text-brand-800 uppercase mb-1">Metodología Usada</label>
                                <input type="text" data-method-idx="${idx}" value="${effectiveMethod}" placeholder="Ej. Cinético UV, GOD-PAP, ELISA..." class="res-method-input w-full px-3 py-1.5 border border-brand-200 rounded-lg text-sm bg-white">
                            </div>
                            <div class="sm:col-span-2">
                                <label class="block text-[11px] font-semibold text-slate-600 uppercase mb-1">Observación / Nota</label>
                                <input type="text" data-note-idx="${idx}" value="${item.notes || ''}" placeholder="Opcional..." class="res-note-input w-full px-3 py-1.5 border border-slate-300 rounded-lg text-sm bg-white">
                            </div>
                        </div>
                    </div>
                `;
            }).join('');

            openModal('modal-results');
        };

        window.saveOrderResults = async function(forceValidate = false) {
            const ord = db.orders.find(o => o.id === activeOrderIdForResults);
            if (!ord) return;

            document.querySelectorAll('.res-value-input').forEach(inp => {
                const idx = parseInt(inp.dataset.resIdx, 10);
                if (ord.items[idx]) ord.items[idx].value = inp.value.trim();
            });
            document.querySelectorAll('.res-method-input').forEach(inp => {
                const idx = parseInt(inp.dataset.methodIdx, 10);
                if (ord.items[idx]) ord.items[idx].method = inp.value.trim();
            });
            document.querySelectorAll('.res-note-input').forEach(inp => {
                const idx = parseInt(inp.dataset.noteIdx, 10);
                if (ord.items[idx]) ord.items[idx].notes = inp.value.trim();
            });

            const checked = document.getElementById('results-validate-checkbox').checked;
            ord.status = (forceValidate || checked) ? 'validated' : 'pending';

            const ok = await syncBranch('orders');
            closeModal('modal-results');
            renderCurrentView();
            if (ok) showToast(ord.status === 'validated' ? 'Resultados y metodologías validados en Firebase' : 'Borrador guardado en Firebase');
        };

        // =====================================================================
        // VISTA 4: CATÁLOGO (PRUEBAS, ÁREAS, PERFILES)
        // =====================================================================
        function renderCatalogView(container) {
            container.innerHTML = `
                <div class="space-y-5 max-w-7xl mx-auto">
                    <div class="bg-white p-4 rounded-2xl border border-slate-200 shadow-xs flex flex-wrap items-center justify-between gap-3">
                        <div class="flex gap-2">
                            <button onclick="catalogTab='tests'; renderCurrentView();" class="px-4 py-2 rounded-xl text-xs font-semibold ${catalogTab==='tests'?'bg-brand-600 text-white':'bg-slate-100 text-slate-700'}">Pruebas (${db.tests.length})</button>
                            <button onclick="catalogTab='areas'; renderCurrentView();" class="px-4 py-2 rounded-xl text-xs font-semibold ${catalogTab==='areas'?'bg-brand-600 text-white':'bg-slate-100 text-slate-700'}">Áreas (${db.areas.length})</button>
                            <button onclick="catalogTab='profiles'; renderCurrentView();" class="px-4 py-2 rounded-xl text-xs font-semibold ${catalogTab==='profiles'?'bg-brand-600 text-white':'bg-slate-100 text-slate-700'}">Perfiles (${db.profiles.length})</button>
                        </div>
                        <div class="flex flex-wrap gap-2">
                            <button onclick="openAreaModal()" class="px-3.5 py-2 rounded-xl text-xs font-semibold bg-slate-100 hover:bg-slate-200 text-slate-700">+ Área</button>
                            <button onclick="openTestModal()" class="px-3.5 py-2 rounded-xl text-xs font-semibold bg-brand-600 hover:bg-brand-700 text-white">+ Prueba</button>
                            <button onclick="openProfileModal()" class="px-3.5 py-2 rounded-xl text-xs font-semibold bg-emerald-600 hover:bg-emerald-700 text-white">+ Perfil</button>
                        </div>
                    </div>

                    <div class="bg-white rounded-2xl border border-slate-200 shadow-xs p-5">
                        ${catalogTab === 'tests' ? `
                            <div class="overflow-x-auto">
                                <table class="w-full text-left border-collapse text-sm">
                                    <thead>
                                        <tr class="bg-slate-50 text-slate-500 text-xs uppercase border-b border-slate-200">
                                            <th class="py-3 px-4">Código</th>
                                            <th class="py-3 px-4">Prueba</th>
                                            <th class="py-3 px-4">Área</th>
                                            <th class="py-3 px-4">Metodología</th>
                                            <th class="py-3 px-4">Unidad / Ref.</th>
                                            <th class="py-3 px-4 text-right">Precio</th>
                                            <th class="py-3 px-4 text-right">Acciones</th>
                                        </tr>
                                    </thead>
                                    <tbody class="divide-y divide-slate-100">
                                        ${db.tests.length === 0 ? `<tr><td colspan="7" class="py-8 text-center text-slate-400">Aún no has creado pruebas. Usa "+ Prueba" para agregarlas.</td></tr>` :
                                        db.tests.map(t => {
                                            const area = db.areas.find(a => a.id === t.areaId);
                                            return `<tr class="hover:bg-slate-50">
                                                <td class="py-3 px-4 font-mono text-xs">${t.code}</td>
                                                <td class="py-3 px-4 font-semibold">${t.name}</td>
                                                <td class="py-3 px-4 text-xs">${area ? area.name : '-'}</td>
                                                <td class="py-3 px-4 text-xs text-slate-600">${t.method || '-'}</td>
                                                <td class="py-3 px-4 text-xs font-mono">${t.unit || ''} • ${getReferenceString(t)}</td>
                                                <td class="py-3 px-4 text-right font-mono">${db.settings.currency} ${Number(t.price || 0).toFixed(2)}</td>
                                                <td class="py-3 px-4 text-right space-x-1 whitespace-nowrap">
                                                    <button onclick="openTestModal('${t.id}')" title="Editar prueba" class="p-1.5 text-slate-600 hover:bg-slate-100 rounded-lg"><i data-lucide="pencil" class="w-4 h-4"></i></button>
                                                    <button onclick="deleteTest('${t.id}')" title="Eliminar prueba" class="p-1.5 text-red-600 hover:bg-red-50 rounded-lg"><i data-lucide="trash-2" class="w-4 h-4"></i></button>
                                                </td>
                                            </tr>`;
                                        }).join('')}
                                    </tbody>
                                </table>
                            </div>
                        ` : catalogTab === 'areas' ? `
                            <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-4">
                                ${db.areas.length === 0 ? `<p class="text-sm text-slate-400 col-span-full py-6 text-center">Aún no has creado áreas clínicas. Usa "+ Área" para agregarlas.</p>` :
                                db.areas.map(a => `
                                    <div class="p-4 rounded-xl border border-slate-200 bg-slate-50 flex justify-between items-start gap-2">
                                        <div>
                                            <h4 class="font-bold text-slate-800">${a.name}</h4>
                                            <p class="text-xs text-slate-500 mt-1">${a.desc || ''}</p>
                                        </div>
                                        <div class="flex gap-1 shrink-0">
                                            <button onclick="openAreaModal('${a.id}')" title="Editar área" class="p-1.5 text-slate-600 hover:bg-white rounded-lg"><i data-lucide="pencil" class="w-3.5 h-3.5"></i></button>
                                            <button onclick="deleteArea('${a.id}')" title="Eliminar área" class="p-1.5 text-red-600 hover:bg-white rounded-lg"><i data-lucide="trash-2" class="w-3.5 h-3.5"></i></button>
                                        </div>
                                    </div>
                                `).join('')}
                            </div>
                        ` : `
                            <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
                                ${db.profiles.length === 0 ? `<p class="text-sm text-slate-400 col-span-full py-6 text-center">Aún no has creado perfiles clínicos. Usa "+ Perfil" para agregarlos.</p>` :
                                db.profiles.map(prf => `
                                    <div class="p-4 rounded-xl border border-slate-200 bg-slate-50 space-y-2">
                                        <div class="flex justify-between items-start gap-2">
                                            <div>
                                                <span class="font-mono text-xs text-brand-700 font-bold">${prf.code}</span>
                                                <h4 class="font-bold text-slate-800">${prf.name}</h4>
                                            </div>
                                            <div class="flex items-center gap-2">
                                                <span class="font-mono font-bold text-sm text-brand-700">${db.settings.currency} ${Number(prf.price || 0).toFixed(2)}</span>
                                                <button onclick="openProfileModal('${prf.id}')" title="Editar perfil" class="p-1.5 text-slate-600 hover:bg-white rounded-lg"><i data-lucide="pencil" class="w-3.5 h-3.5"></i></button>
                                                <button onclick="deleteProfile('${prf.id}')" title="Eliminar perfil" class="p-1.5 text-red-600 hover:bg-white rounded-lg"><i data-lucide="trash-2" class="w-3.5 h-3.5"></i></button>
                                            </div>
                                        </div>
                                        <p class="text-xs text-slate-500">${prf.desc || ''}</p>
                                        <p class="text-xs text-slate-600 font-medium">${(prf.testIds || []).length} pruebas incluidas</p>
                                    </div>
                                `).join('')}
                            </div>
                        `}
                    </div>
                </div>
            `;
        }

        window.openAreaModal = function(areaId = null) {
            document.getElementById('form-area').reset();
            document.getElementById('area-id').value = '';
            if (areaId) {
                const a = db.areas.find(item => item.id === areaId);
                if (a) {
                    document.getElementById('modal-area-title').textContent = 'Editar Área Clínica';
                    document.getElementById('area-id').value = a.id;
                    document.getElementById('area-name').value = a.name;
                    document.getElementById('area-desc').value = a.desc || '';
                }
            } else {
                document.getElementById('modal-area-title').textContent = 'Nueva Área Clínica';
            }
            openModal('modal-area');
        };

        window.saveArea = async function(e) {
            e.preventDefault();
            const id = document.getElementById('area-id').value;
            const payload = {
                id: id || ('area_' + Date.now()),
                name: document.getElementById('area-name').value.trim(),
                desc: document.getElementById('area-desc').value.trim()
            };
            if (id) {
                const idx = db.areas.findIndex(a => a.id === id);
                if (idx !== -1) db.areas[idx] = payload;
            } else {
                db.areas.push(payload);
            }
            const ok = await syncBranch('areas');
            closeModal('modal-area');
            renderCurrentView();
            if (ok) showToast(id ? 'Área actualizada en Firebase' : 'Área guardada en Firebase');
        };

        window.deleteArea = async function(id) {
            if (!confirm('¿Eliminar esta área clínica?')) return;
            db.areas = db.areas.filter(a => a.id !== id);
            const ok = await syncBranch('areas');
            renderCurrentView();
            if (ok) showToast('Área eliminada');
        };

        window.toggleRefTypeFields = function() {
            const type = document.getElementById('test-ref-type').value;
            document.getElementById('ref-numeric-general').classList.toggle('hidden', type !== 'numeric_general');
            document.getElementById('ref-numeric-sex').classList.toggle('hidden', type !== 'numeric_sex');
        };

        window.openTestModal = function(testId = null) {
            document.getElementById('form-test').reset();
            document.getElementById('test-id').value = '';
            document.getElementById('test-area').innerHTML = db.areas.length
                ? db.areas.map(a => `<option value="${a.id}">${a.name}</option>`).join('')
                : `<option value="">Crea primero un área en "+ Área"</option>`;
            if (testId) {
                const t = db.tests.find(item => item.id === testId);
                if (t) {
                    document.getElementById('modal-test-title').textContent = 'Editar Prueba de Laboratorio';
                    document.getElementById('test-id').value = t.id;
                    document.getElementById('test-code').value = t.code;
                    document.getElementById('test-name').value = t.name;
                    document.getElementById('test-area').value = t.areaId;
                    document.getElementById('test-price').value = t.price ?? 0;
                    document.getElementById('test-unit').value = t.unit || '';
                    document.getElementById('test-method').value = t.method || '';
                    document.getElementById('test-ref-type').value = t.refType || 'numeric_general';
                    document.getElementById('test-min').value = t.min ?? '';
                    document.getElementById('test-max').value = t.max ?? '';
                    document.getElementById('test-min-m').value = t.minM ?? '';
                    document.getElementById('test-max-m').value = t.maxM ?? '';
                    document.getElementById('test-min-f').value = t.minF ?? '';
                    document.getElementById('test-max-f').value = t.maxF ?? '';
                    document.getElementById('test-ref-text').value = t.refText || '';
                }
            } else {
                document.getElementById('modal-test-title').textContent = 'Nueva Prueba de Laboratorio';
            }
            toggleRefTypeFields();
            openModal('modal-test');
        };

        window.saveTest = async function(e) {
            e.preventDefault();
            const areaVal = document.getElementById('test-area').value;
            if (!areaVal) {
                showToast('Crea o selecciona un área clínica antes de guardar la prueba', 'error');
                return;
            }
            const id = document.getElementById('test-id').value;
            const payload = {
                id: id || ('t_' + Date.now()),
                code: document.getElementById('test-code').value.trim().toUpperCase(),
                name: document.getElementById('test-name').value.trim(),
                areaId: areaVal,
                price: parseFloat(document.getElementById('test-price').value) || 0,
                unit: document.getElementById('test-unit').value.trim(),
                method: document.getElementById('test-method').value.trim(),
                refType: document.getElementById('test-ref-type').value,
                min: document.getElementById('test-min').value,
                max: document.getElementById('test-max').value,
                minM: document.getElementById('test-min-m').value,
                maxM: document.getElementById('test-max-m').value,
                minF: document.getElementById('test-min-f').value,
                maxF: document.getElementById('test-max-f').value,
                refText: document.getElementById('test-ref-text').value.trim()
            };
            if (id) {
                const idx = db.tests.findIndex(t => t.id === id);
                if (idx !== -1) db.tests[idx] = payload;
            } else {
                db.tests.push(payload);
            }
            const ok = await syncBranch('tests');
            closeModal('modal-test');
            renderCurrentView();
            if (ok) showToast(id ? 'Prueba actualizada en Firebase' : 'Prueba guardada en Firebase');
        };

        window.deleteTest = async function(id) {
            if (!confirm('¿Eliminar esta prueba del catálogo?')) return;
            db.tests = db.tests.filter(t => t.id !== id);
            const ok = await syncBranch('tests');
            renderCurrentView();
            if (ok) showToast('Prueba eliminada');
        };

        let profileSelectedTestIds = new Set();

        window.openProfileModal = function(profileId = null) {
            document.getElementById('form-profile').reset();
            document.getElementById('profile-id').value = '';
            profileSelectedTestIds = new Set();

            if (profileId) {
                const prf = db.profiles.find(item => item.id === profileId);
                if (prf) {
                    document.getElementById('modal-profile-title').textContent = 'Editar Perfil Clínico';
                    document.getElementById('profile-id').value = prf.id;
                    document.getElementById('profile-code').value = prf.code;
                    document.getElementById('profile-name').value = prf.name;
                    document.getElementById('profile-desc').value = prf.desc || '';
                    document.getElementById('profile-price').value = prf.price ?? 0;
                    profileSelectedTestIds = new Set(prf.testIds || []);
                }
            } else {
                document.getElementById('modal-profile-title').textContent = 'Crear Nuevo Perfil Clínico';
            }

            renderProfileChecklist('');
            openModal('modal-profile');
        };

        window.toggleProfileTestSelection = function(testId, checked) {
            if (checked) profileSelectedTestIds.add(testId);
            else profileSelectedTestIds.delete(testId);
        };

        window.filterProfileTestsList = function() {
            renderProfileChecklist(document.getElementById('profile-test-search').value.toLowerCase());
        };

        function renderProfileChecklist(query) {
            const list = db.tests.filter(t => t.name.toLowerCase().includes(query) || t.code.toLowerCase().includes(query));
            document.getElementById('profile-tests-checklist').innerHTML = list.map(t => `
                <label class="flex items-center gap-2 text-xs p-1.5 rounded bg-white border border-slate-200 cursor-pointer">
                    <input type="checkbox" class="prf-test-cb rounded text-brand-600" value="${t.id}" ${profileSelectedTestIds.has(t.id) ? 'checked' : ''} onchange="toggleProfileTestSelection('${t.id}', this.checked)">
                    <span class="font-mono text-slate-500">${t.code}</span>
                    <span class="font-medium text-slate-800">${t.name}</span>
                </label>
            `).join('') || `<p class="text-xs text-slate-400">No hay pruebas disponibles.</p>`;
        }

        window.saveProfile = async function(e) {
            e.preventDefault();
            const testIds = [...profileSelectedTestIds];
            if (!testIds.length) {
                showToast('Selecciona al menos una prueba para el perfil', 'error');
                return;
            }
            const id = document.getElementById('profile-id').value;
            const payload = {
                id: id || ('prf_' + Date.now()),
                code: document.getElementById('profile-code').value.trim().toUpperCase(),
                name: document.getElementById('profile-name').value.trim(),
                desc: document.getElementById('profile-desc').value.trim(),
                price: parseFloat(document.getElementById('profile-price').value) || 0,
                testIds
            };
            if (id) {
                const idx = db.profiles.findIndex(p => p.id === id);
                if (idx !== -1) db.profiles[idx] = payload;
            } else {
                db.profiles.push(payload);
            }
            const ok = await syncBranch('profiles');
            closeModal('modal-profile');
            renderCurrentView();
            if (ok) showToast(id ? 'Perfil actualizado en Firebase' : 'Perfil guardado en Firebase');
        };

        window.deleteProfile = async function(id) {
            if (!confirm('¿Eliminar este perfil clínico?')) return;
            db.profiles = db.profiles.filter(p => p.id !== id);
            const ok = await syncBranch('profiles');
            renderCurrentView();
            if (ok) showToast('Perfil eliminado');
        };

        // =====================================================================
        // VISTA 5: CONFIGURACIÓN, LOGO, FIRMA Y REINICIO DE BASE
        // =====================================================================
        function compressImageFile(file, maxSize = 260, quality = 0.85) {
            return new Promise((resolve, reject) => {
                const reader = new FileReader();
                reader.onload = (ev) => {
                    const img = new Image();
                    img.onload = () => {
                        let w = img.width;
                        let h = img.height;
                        if (w > maxSize || h > maxSize) {
                            if (w >= h) {
                                h = Math.round((h * maxSize) / w);
                                w = maxSize;
                            } else {
                                w = Math.round((w * maxSize) / h);
                                h = maxSize;
                            }
                        }
                        const canvas = document.createElement('canvas');
                        canvas.width = w;
                        canvas.height = h;
                        const ctx = canvas.getContext('2d');
                        ctx.drawImage(img, 0, 0, w, h);
                        const mime = file.type === 'image/png' ? 'image/png' : 'image/jpeg';
                        resolve(canvas.toDataURL(mime, quality));
                    };
                    img.onerror = reject;
                    img.src = ev.target.result;
                };
                reader.onerror = reject;
                reader.readAsDataURL(file);
            });
        }

        window.handleLogoUpload = async function(input) {
            const file = input.files && input.files[0];
            if (!file) return;
            try {
                const dataUrl = await compressImageFile(file, 260, 0.85);
                db.settings.logo = dataUrl;
                applyLabBranding();
                renderCurrentView();
                const ok = await syncBranch('settings');
                if (ok) showToast('Logo guardado en Firebase y sincronizado en todos tus dispositivos');
            } catch (err) {
                console.error('Error cargando logo:', err);
                showToast('No se pudo cargar la imagen del logo', 'error');
            }
        };

        window.applyLogoUrl = async function() {
            const url = document.getElementById('cfg-logo-url').value.trim();
            db.settings.logo = url;
            applyLabBranding();
            renderCurrentView();
            const ok = await syncBranch('settings');
            if (ok) showToast('URL del logo guardada en Firebase');
        };

        window.updateLogoSize = async function(val) {
            db.settings.logoWidth = parseInt(val, 10) || 56;
            const label = document.getElementById('cfg-logo-size-val');
            if (label) label.textContent = `${db.settings.logoWidth} px`;
            await syncBranch('settings');
        };

        window.removeLabLogo = async function() {
            db.settings.logo = '';
            applyLabBranding();
            renderCurrentView();
            const ok = await syncBranch('settings');
            if (ok) showToast('Logo eliminado de Firebase');
        };

        window.handleSignatureUpload = async function(input) {
            const file = input.files && input.files[0];
            if (!file) return;
            try {
                const dataUrl = await compressImageFile(file, 320, 0.85);
                db.settings.signature = dataUrl;
                renderCurrentView();
                const ok = await syncBranch('settings');
                if (ok) showToast('Firma/sello guardado en Firebase');
            } catch (err) {
                console.error('Error cargando firma:', err);
                showToast('No se pudo cargar la firma/sello', 'error');
            }
        };

        window.removeLabSignature = async function() {
            db.settings.signature = '';
            renderCurrentView();
            const ok = await syncBranch('settings');
            if (ok) showToast('Firma/sello eliminado');
        };

        window.forceFullSyncToCloud = async function() {
            const ok = await saveFullDB();
            if (ok) showToast('Base de datos sincronizada en Firebase');
        };

        window.resetFreshDatabase = async function() {
            if (!confirm(`¿Vaciar y dejar en blanco la base de datos en ${DB_PATH}? Se borrarán pacientes, órdenes, pruebas, áreas y perfiles de esta conexión.`)) return;
            db = createEmptyFreshDb();
            applyLabBranding();
            const ok = await saveFullDB();
            renderCurrentView();
            if (ok) showToast('Base de datos reiniciada en cero en Firebase');
        };

        function renderSettingsView(container) {
            const logoW = db.settings.logoWidth || 56;
            container.innerHTML = `
                <div class="max-w-3xl mx-auto bg-white rounded-2xl border border-slate-200 shadow-xs p-6 space-y-6">
                    <div class="flex flex-wrap items-center justify-between gap-3">
                        <div>
                            <h3 class="text-lg font-bold text-slate-800">Identidad, Logo y Datos del Laboratorio</h3>
                            <p class="text-xs text-slate-500 mt-0.5">Ruta activa: <code class="font-mono text-brand-700">${DB_PATH}</code></p>
                        </div>
                        <div class="flex flex-wrap gap-2">
                            <button type="button" onclick="resetFreshDatabase()" class="px-3.5 py-2 rounded-xl text-xs font-semibold bg-red-50 text-red-700 border border-red-200 hover:bg-red-100 flex items-center gap-1.5">
                                <i data-lucide="rotate-ccw" class="w-4 h-4"></i> Reiniciar base en cero
                            </button>
                            <button type="button" onclick="forceFullSyncToCloud()" class="px-3.5 py-2 rounded-xl text-xs font-semibold bg-emerald-50 text-emerald-700 border border-emerald-200 hover:bg-emerald-100 flex items-center gap-1.5">
                                <i data-lucide="cloud-upload" class="w-4 h-4"></i> Forzar respaldo en nube
                            </button>
                        </div>
                    </div>

                    <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
                        <div class="p-4 rounded-xl border border-slate-200 bg-slate-50/70 space-y-3">
                            <div class="flex items-center justify-between">
                                <span class="text-xs font-bold uppercase text-slate-700">Logo del Laboratorio</span>
                                ${db.settings.logo ? `<button type="button" onclick="removeLabLogo()" class="text-xs text-red-600 hover:underline font-medium">Quitar</button>` : ''}
                            </div>
                            <div class="h-28 rounded-xl bg-white border border-dashed border-slate-300 flex items-center justify-center p-2 overflow-hidden">
                                ${db.settings.logo
                                    ? `<img src="${db.settings.logo}" alt="Vista previa del logo" style="max-height:92px; max-width:100%;" class="object-contain">`
                                    : `<span class="text-xs text-slate-400">Sin logo cargado</span>`
                                }
                            </div>
                            <div>
                                <label class="block text-[11px] font-semibold text-slate-600 mb-1">Subir imagen (PNG/JPG):</label>
                                <input type="file" id="cfg-logo-file" accept="image/*" onchange="handleLogoUpload(this)" class="block w-full text-xs text-slate-600 file:mr-3 file:rounded-lg file:border-0 file:bg-brand-50 file:px-3 file:py-1.5 file:text-xs file:font-semibold file:text-brand-700 hover:file:bg-brand-100 cursor-pointer">
                            </div>
                            <div>
                                <label class="block text-[11px] font-semibold text-slate-600 mb-1">O pegar enlace URL del logo:</label>
                                <div class="flex gap-1.5">
                                    <input type="url" id="cfg-logo-url" value="${db.settings.logo && db.settings.logo.startsWith('http') ? db.settings.logo : ''}" placeholder="https://..." class="flex-1 px-2.5 py-1.5 border border-slate-300 rounded-lg text-xs bg-white">
                                    <button type="button" onclick="applyLogoUrl()" class="px-2.5 py-1.5 bg-slate-800 text-white rounded-lg text-xs font-medium">Usar</button>
                                </div>
                            </div>
                            <div>
                                <div class="flex justify-between text-[11px] text-slate-600 mb-1">
                                    <span>Tamaño del logo en el informe:</span>
                                    <span id="cfg-logo-size-val" class="font-mono font-semibold">${logoW} px</span>
                                </div>
                                <input type="range" min="36" max="120" value="${logoW}" onchange="updateLogoSize(this.value)" class="w-full accent-brand-600">
                            </div>
                        </div>

                        <div class="p-4 rounded-xl border border-slate-200 bg-slate-50/70 space-y-3">
                            <div class="flex items-center justify-between">
                                <span class="text-xs font-bold uppercase text-slate-700">Firma / Sello Digital</span>
                                ${db.settings.signature ? `<button type="button" onclick="removeLabSignature()" class="text-xs text-red-600 hover:underline font-medium">Quitar</button>` : ''}
                            </div>
                            <div class="h-28 rounded-xl bg-white border border-dashed border-slate-300 flex items-center justify-center p-2 overflow-hidden">
                                ${db.settings.signature
                                    ? `<img src="${db.settings.signature}" alt="Vista previa de firma" style="max-height:92px; max-width:100%;" class="object-contain">`
                                    : `<span class="text-xs text-slate-400">Sin firma/sello</span>`
                                }
                            </div>
                            <div>
                                <label class="block text-[11px] font-semibold text-slate-600 mb-1">Subir imagen de firma/sello:</label>
                                <input type="file" id="cfg-signature-file" accept="image/*" onchange="handleSignatureUpload(this)" class="block w-full text-xs text-slate-600 file:mr-3 file:rounded-lg file:border-0 file:bg-brand-50 file:px-3 file:py-1.5 file:text-xs file:font-semibold file:text-brand-700 hover:file:bg-brand-100 cursor-pointer">
                            </div>
                        </div>
                    </div>

                    <form onsubmit="saveSettingsForm(event)" class="space-y-4 pt-2 border-t border-slate-200">
                        <div>
                            <label class="block text-xs font-semibold text-slate-700 uppercase mb-1">Nombre del Laboratorio</label>
                            <input type="text" id="cfg-name" value="${db.settings.name || ''}" class="w-full px-3.5 py-2 border border-slate-300 rounded-xl text-sm">
                        </div>
                        <div>
                            <label class="block text-xs font-semibold text-slate-700 uppercase mb-1">Subtítulo / Especialidad</label>
                            <input type="text" id="cfg-subtitle" value="${db.settings.subtitle || ''}" class="w-full px-3.5 py-2 border border-slate-300 rounded-xl text-sm">
                        </div>
                        <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
                            <div>
                                <label class="block text-xs font-semibold text-slate-700 uppercase mb-1">Dirección</label>
                                <input type="text" id="cfg-address" value="${db.settings.address || ''}" class="w-full px-3.5 py-2 border border-slate-300 rounded-xl text-sm">
                            </div>
                            <div>
                                <label class="block text-xs font-semibold text-slate-700 uppercase mb-1">Teléfono / WhatsApp</label>
                                <input type="text" id="cfg-phone" value="${db.settings.phone || ''}" class="w-full px-3.5 py-2 border border-slate-300 rounded-xl text-sm">
                            </div>
                        </div>
                        <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
                            <div>
                                <label class="block text-xs font-semibold text-slate-700 uppercase mb-1">Director / Responsable</label>
                                <input type="text" id="cfg-director" value="${db.settings.directorName || ''}" class="w-full px-3.5 py-2 border border-slate-300 rounded-xl text-sm">
                            </div>
                            <div>
                                <label class="block text-xs font-semibold text-slate-700 uppercase mb-1">Título / Registro</label>
                                <input type="text" id="cfg-director-title" value="${db.settings.directorTitle || ''}" class="w-full px-3.5 py-2 border border-slate-300 rounded-xl text-sm">
                            </div>
                        </div>
                        <div class="pt-3 flex justify-end">
                            <button type="submit" class="px-5 py-2.5 bg-brand-600 hover:bg-brand-700 text-white text-sm font-semibold rounded-xl shadow-xs">Guardar Configuración en Firebase</button>
                        </div>
                    </form>
                </div>
            `;
        }

        window.saveSettingsForm = async function(e) {
            e.preventDefault();
            db.settings.name = document.getElementById('cfg-name').value.trim();
            db.settings.subtitle = document.getElementById('cfg-subtitle').value.trim();
            db.settings.address = document.getElementById('cfg-address').value.trim();
            db.settings.phone = document.getElementById('cfg-phone').value.trim();
            db.settings.directorName = document.getElementById('cfg-director').value.trim();
            db.settings.directorTitle = document.getElementById('cfg-director-title').value.trim();
            applyLabBranding();
            const ok = await syncBranch('settings');
            if (ok) showToast('Configuración guardada y sincronizada en Firebase');
        };

        // =====================================================================
        // INFORME CLÍNICO (CON METODOLOGÍA POR PRUEBA / RESULTADO)
        // =====================================================================
        function buildReportSheets(ord, pat, mode = 'area') {
            const groupedMap = new Map();

            const addToGroup = (key, title, subtitle, item) => {
                if (!groupedMap.has(key)) {
                    groupedMap.set(key, { title, subtitle, items: [] });
                }
                groupedMap.get(key).items.push(item);
            };

            if (mode === 'profile') {
                const assignedTestIds = new Set();
                const ordProfiles = (ord.selectedProfileIds || [])
                    .map(pid => db.profiles.find(p => p.id === pid))
                    .filter(Boolean);

                const orderTestIdSet = new Set(ord.items.map(i => i.testId));
                const activeProfiles = ordProfiles.length
                    ? ordProfiles
                    : db.profiles.filter(prf => (prf.testIds || []).some(tid => orderTestIdSet.has(tid)));

                activeProfiles.forEach(prf => {
                    const prfTestSet = new Set(prf.testIds || []);
                    ord.items.forEach(item => {
                        if (prfTestSet.has(item.testId)) {
                            addToGroup(
                                `prf_${prf.id}`,
                                `Perfil: ${prf.name}`,
                                prf.desc || `Código: ${prf.code}`,
                                item
                            );
                            assignedTestIds.add(item.testId);
                        }
                    });
                });

                ord.items.forEach(item => {
                    if (!assignedTestIds.has(item.testId)) {
                        const test = db.tests.find(t => t.id === item.testId);
                        const area = test ? db.areas.find(a => a.id === test.areaId) : null;
                        addToGroup(
                            'individuales',
                            'Pruebas Individuales',
                            area ? `Área: ${area.name}` : 'Determinaciones puntuales',
                            item
                        );
                    }
                });
            } else {
                ord.items.forEach(item => {
                    const test = db.tests.find(t => t.id === item.testId) || { name: item.testId, unit: '', refType: 'text' };
                    const area = db.areas.find(a => a.id === test.areaId);
                    const key = area ? area.id : 'sin_categoria';
                    const title = area ? area.name : 'General / Sin Categoría';
                    const subtitle = area && area.desc ? area.desc : 'Análisis Clínicos';
                    addToGroup(key, title, subtitle, item);
                });
            }

            if (groupedMap.size === 0) {
                groupedMap.set('empty', { title: 'Resultados de Laboratorio', subtitle: '', items: ord.items || [] });
            }

            return [...groupedMap.values()];
        }

        function renderReportSheetsHtml(ord, pat, sheets, mode) {
            const logoW = db.settings.logoWidth || 56;
            const totalPages = sheets.length;
            const phoneVal = ord.phone || pat.phone || '-';
            const addrVal = ord.address || pat.address || '-';

            return sheets.map((sheet, pageIndex) => {
                const rowsHtml = sheet.items.map(item => {
                    const test = db.tests.find(t => t.id === item.testId) || { name: item.testId, unit: '', refType: 'text', method: '' };
                    const ev = evaluateResultStatus(test, item.value, pat.sex);
                    const isHigh = ev.status === 'high';
                    const isLow = ev.status === 'low';
                    const flagColor = (isHigh || isLow) ? 'text-red-600 font-bold' : 'text-slate-800 font-semibold';
                    const arrowBadge = getOutOfRangeArrowHtml(ev.status, true);
                    const usedMethod = (item.method !== undefined && item.method !== null && item.method !== '')
                        ? item.method
                        : (test.method || '-');

                    return `
                        <tr class="border-b border-slate-200 text-xs ${(isHigh || isLow) ? 'bg-red-50/40' : ''}">
                            <td class="py-2 pr-2 font-medium text-slate-800">
                                <div>${test.name}</div>
                                <div class="text-[10px] text-brand-800 font-normal mt-0.5"><span class="font-semibold">Metodología:</span> ${usedMethod}</div>
                                ${item.notes ? `<div class="text-[11px] text-slate-500 font-normal mt-0.5">${item.notes}</div>` : ''}
                            </td>
                            <td class="py-2 px-2 font-mono ${flagColor} whitespace-nowrap">${item.value || '-'}${arrowBadge}</td>
                            <td class="py-2 px-2 text-slate-600">${test.unit || ''}</td>
                            <td class="py-2 pl-2 font-mono text-slate-600">${ev.refString}</td>
                        </tr>
                    `;
                }).join('');

                return `
                    <div class="report-sheet">
                        <div>
                            <div class="border-b-2 border-slate-800 pb-3.5 mb-4 flex justify-between items-start gap-4">
                                <div class="flex items-start gap-3.5">
                                    ${db.settings.logo ? `<img src="${db.settings.logo}" alt="Logo Laboratorio" style="width:${logoW}px; height:${logoW}px;" class="object-contain shrink-0">` : ''}
                                    <div>
                                        <h2 class="text-lg font-bold text-slate-900">${db.settings.name}</h2>
                                        <p class="text-xs text-slate-600">${db.settings.subtitle}</p>
                                        <p class="text-[11px] text-slate-500 mt-0.5">${db.settings.address} • ${db.settings.phone}</p>
                                    </div>
                                </div>
                                <div class="text-right text-xs">
                                    <p class="font-mono font-bold text-slate-800">ORDEN: ${ord.id}</p>
                                    <p class="text-slate-500">${formatDate(ord.createdAt)}</p>
                                    <p class="text-[11px] font-semibold text-brand-700 mt-1">Hoja ${pageIndex + 1} de ${totalPages}</p>
                                </div>
                            </div>

                            <div class="bg-slate-50 border border-slate-200 rounded-lg p-3 mb-4 grid grid-cols-1 sm:grid-cols-2 gap-x-4 gap-y-1.5 text-xs">
                                <div><span class="text-slate-500">Paciente:</span> <strong class="text-slate-800">${pat.name}</strong></div>
                                <div><span class="text-slate-500">CI:</span> <strong class="font-mono text-slate-800">${pat.ci}</strong></div>
                                <div><span class="text-slate-500">Edad:</span> <strong class="text-slate-800">${calculateAge(pat.dob)}</strong></div>
                                <div><span class="text-slate-500">Sexo:</span> <strong class="text-slate-800">${formatSexLabel(pat.sex)}</strong></div>
                                <div><span class="text-slate-500">Celular:</span> <strong class="font-mono text-slate-800">${phoneVal}</strong></div>
                                <div><span class="text-slate-500">Solicitante:</span> <strong class="text-slate-800">${ord.doctor || 'Particular'}</strong></div>
                                <div class="sm:col-span-2"><span class="text-slate-500">Residencia / Domicilio:</span> <strong class="text-slate-800">${addrVal}</strong></div>
                            </div>

                            <div class="mb-3 px-3 py-2 rounded-lg bg-brand-50/70 border border-brand-200 flex items-center justify-between">
                                <div>
                                    <span class="text-[10px] font-bold uppercase tracking-wider text-brand-700 block">${mode === 'profile' ? 'Perfil / Sección' : 'Categoría / Área Clínica'}</span>
                                    <h3 class="text-sm font-bold text-slate-900">${sheet.title}</h3>
                                </div>
                                ${sheet.subtitle ? `<span class="text-[11px] text-slate-600 text-right max-w-xs">${sheet.subtitle}</span>` : ''}
                            </div>

                            <table class="w-full text-left border-collapse">
                                <thead>
                                    <tr class="border-b border-slate-400 text-[11px] uppercase text-slate-600">
                                        <th class="py-1.5 pr-2">Determinación y Metodología</th>
                                        <th class="py-1.5 px-2">Resultado</th>
                                        <th class="py-1.5 px-2">Unidad</th>
                                        <th class="py-1.5 pl-2">Valores de Referencia</th>
                                    </tr>
                                </thead>
                                <tbody>${rowsHtml}</tbody>
                            </table>
                        </div>

                        <div class="pt-8 mt-6 border-t border-slate-200 flex justify-between items-end text-xs">
                            <div class="text-slate-500 text-[11px]">Estado: ${ord.status === 'validated' ? 'VALIDADO CLÍNICAMENTE' : 'BORRADOR / PENDIENTE'}</div>
                            <div class="text-center w-64 border-t border-slate-700 pt-1.5">
                                ${db.settings.signature ? `<img src="${db.settings.signature}" alt="Firma" class="h-12 mx-auto mb-1 object-contain">` : ''}
                                <p class="font-bold text-slate-900">${db.settings.directorName}</p>
                                <p class="text-[11px] text-slate-600">${db.settings.directorTitle}</p>
                            </div>
                        </div>
                    </div>
                `;
            }).join('');
        }

        function refreshCurrentReport() {
            const ord = db.orders.find(o => o.id === currentReportOrderId);
            if (!ord) return;
            const pat = db.patients.find(p => p.id === ord.patientId) || { name: 'Paciente', ci: '-', sex: 'M', dob: '', phone: '', address: '' };
            const sheets = buildReportSheets(ord, pat, reportGroupMode);
            document.getElementById('print-area').innerHTML = renderReportSheetsHtml(ord, pat, sheets, reportGroupMode);
        }

        window.changeReportGroupMode = function(mode) {
            reportGroupMode = mode === 'profile' ? 'profile' : 'area';
            refreshCurrentReport();
        };

        window.openReportModal = function(orderId) {
            const ord = db.orders.find(o => o.id === orderId);
            if (!ord) return;
            currentReportOrderId = orderId;
            const modeSelect = document.getElementById('report-group-mode');
            if (modeSelect) modeSelect.value = reportGroupMode;
            refreshCurrentReport();
            document.getElementById('pdf-fallback-bar').classList.add('hidden');
            openModal('modal-report');
        };

        window.handleSmartPrint = function() {
            window.print();
        };

        window.generateReportPDF = async function() {
            const sheets = document.querySelectorAll('#print-area .report-sheet');
            if (!sheets.length || !window.html2canvas || !window.jspdf) {
                window.print();
                return;
            }
            try {
                const { jsPDF } = window.jspdf;
                const pdf = new jsPDF('p', 'mm', 'letter');
                const pdfWidth = pdf.internal.pageSize.getWidth();
                const pdfPageHeight = pdf.internal.pageSize.getHeight();

                for (let i = 0; i < sheets.length; i++) {
                    const canvas = await window.html2canvas(sheets[i], { scale: 2, useCORS: true });
                    const imgData = canvas.toDataURL('image/png');
                    const imgHeight = (canvas.height * pdfWidth) / canvas.width;
                    if (i > 0) pdf.addPage();
                    pdf.addImage(imgData, 'PNG', 0, 0, pdfWidth, Math.min(imgHeight, pdfPageHeight));
                }

                pdf.save(`Informe_${currentReportOrderId || 'LIMS'}_${reportGroupMode}.pdf`);
                showToast(`PDF generado en ${sheets.length} ${sheets.length === 1 ? 'hoja' : 'hojas'}`);
            } catch (e) {
                console.error(e);
                showToast('No se pudo exportar PDF directamente, usa Imprimir.', 'error');
            }
        };

        window.downloadPortableApp = function() {
            const clone = document.documentElement.cloneNode(true);
            const blob = new Blob(['<!DOCTYPE html>\n' + clone.outerHTML], { type: 'text/html;charset=utf-8' });
            const url = URL.createObjectURL(blob);
            const a = document.createElement('a');
            a.href = url;
            a.download = 'lims_san_miguel_v4.html';
            a.click();
            URL.revokeObjectURL(url);
            showToast('Archivo HTML descargado');
        };

        lucide.createIcons();
    </script>

</body></html>
```[cite: 10]
