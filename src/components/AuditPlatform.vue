<script setup>
import { ref, reactive, computed } from 'vue';
import { 
  AlertCircle, 
  CheckCircle2, 
  XCircle, 
  ChevronRight, 
  Download, 
  LogOut, 
  LayoutDashboard, 
  FileText, 
  History, 
  ShieldCheck, 
  Building2, 
  User, 
  Lock,
  ArrowLeft,
  PieChart,
  AlertTriangle
} from 'lucide-vue-next';

// --- ESTADO DE LA APLICACIÓN ---
const currentScreen = ref('login');
const currentDomain = ref('Organizativo');
const isHistoryView = ref(false); // Para saber si estamos viendo un reporte histórico

// Estado del formulario y auditoría
const auditData = reactive({
  empresa: '',
  ruc: '',
  sector: '',
  tamano: '',
  responsable: '',
  email: '',
  responses: {},
  observaciones: {}
});

// --- BASE DE DATOS DE PREGUNTAS (REQ RF-04, RF-14) ---
const questions = {
  'Organizativo': [
    { id: 'C-01', text: '¿La empresa cuenta con un Manual o Política de Seguridad de la Información formalmente aprobada?' },
    { id: 'C-02', text: '¿Se han definido roles y responsabilidades para la gestión de la seguridad de la información?' },
    { id: 'C-03', text: '¿Existe un inventario actualizado de activos informáticos (equipos, sistemas, datos importantes)?' },
    { id: 'C-04', text: '¿La información de la empresa se encuentra clasificada según su importancia o sensibilidad?' },
    { id: 'C-05', text: '¿Existe un procedimiento formal para otorgar y revocar accesos a los sistemas informáticos?' },
    { id: 'C-06', text: '¿Se registran y documentan los incidentes de seguridad que ocurren en la empresa?' }
  ],
  'Personas': [
    { id: 'C-07', text: '¿El personal recibe capacitaciones periódicas en temas de seguridad de la información o ciberseguridad?' },
    { id: 'C-08', text: '¿Los trabajadores firman algún compromiso o política de uso aceptable de los recursos tecnológicos?' },
    { id: 'C-09', text: '¿Cada usuario tiene credenciales de acceso individuales (no compartidas)?' },
    { id: 'C-10', text: '¿Se controla el acceso a sistemas cuando ingresa o deja la empresa un trabajador (alta/baja de usuarios)?' }
  ],
  'Físico': [
    { id: 'C-11', text: '¿Los equipos críticos están en áreas con acceso restringido (oficinas cerradas, ambientes controlados)?' },
    { id: 'C-12', text: '¿Existe control de ingreso y salida de equipos informáticos?' },
    { id: 'C-13', text: '¿La empresa cuenta con medidas básicas de protección física (extintores, protección contra sobrecarga, humedad, etc.)?' }
  ],
  'Tecnológico': [
    { id: 'C-14', text: '¿Se utiliza software antivirus o antimalware actualizado en los equipos de la empresa?' },
    { id: 'C-15', text: '¿Se realizan copias de seguridad periódicas de la información importante?' },
    { id: 'C-16', text: '¿La empresa cuenta con algún firewall o sistema de filtrado para proteger su red?' },
    { id: 'C-17', text: '¿Los sistemas y programas se mantienen actualizados (parches, nuevas versiones)?' },
    { id: 'C-18', text: '¿Existe control sobre el uso de dispositivos externos (USB, discos externos, etc.)?' },
    { id: 'C-19', text: '¿Se registran y revisan periódicamente logs o registros de auditoría de los sistemas principales?' },
    { id: 'C-20', text: '¿La red inalámbrica (Wi-Fi) tiene configuración segura (contraseñas fuertes, cifrado, etc.)?' }
  ]
};

// Datos Mock para el historial
const mockHistory = [
  { fecha: '2024-11-15', empresa: 'Comercial San Miguel SAC', sector: 'Comercio', cumplimiento: 65, riesgo: 'Medio' },
  { fecha: '2024-10-28', empresa: 'Servicios Tech Global', sector: 'Servicios', cumplimiento: 92, riesgo: 'Bajo' },
  { fecha: '2024-10-10', empresa: 'Industrias del Sur', sector: 'Manufactura', cumplimiento: 35, riesgo: 'Alto' }
];

// --- LÓGICA CALCULADA (REQ RF-07) ---
const results = computed(() => {
  const totalQuestions = Object.keys(questions).reduce((sum, domain) => sum + questions[domain].length, 0);
  const answered = Object.keys(auditData.responses).length;
  
  // Cálculo ponderado: Cumple (1), Parcial (0.5), No cumple (0)
  const cumple = Object.values(auditData.responses).filter(r => r === 'Cumple').length;
  const cumpleParcial = Object.values(auditData.responses).filter(r => r === 'Cumple parcialmente').length;
  
  // Evitar división por cero
  const percentage = totalQuestions > 0 
    ? Math.round(((cumple * 1 + cumpleParcial * 0.5) / totalQuestions) * 100) 
    : 0;
  
  return {
    total: percentage,
    progress: Math.round((answered / totalQuestions) * 100),
    byDomain: Object.keys(questions).map(domain => {
      const domainQuestions = questions[domain];
      const domainCumple = domainQuestions.filter(q => auditData.responses[q.id] === 'Cumple').length;
      const domainParcial = domainQuestions.filter(q => auditData.responses[q.id] === 'Cumple parcialmente').length;
      return {
        domain,
        percentage: Math.round(((domainCumple * 1 + domainParcial * 0.5) / domainQuestions.length) * 100)
      };
    })
  };
});

// Determinación de riesgo visual (Semáforo)
const riskInfo = computed(() => {
  if (results.value.total >= 80) return { level: 'Bajo', label: 'Seguridad Robusta', color: 'text-emerald-700 bg-emerald-50 border-emerald-200', icon: CheckCircle2 };
  if (results.value.total >= 50) return { level: 'Medio', label: 'Requiere Atención', color: 'text-amber-700 bg-amber-50 border-amber-200', icon: AlertTriangle };
  return { level: 'Alto', label: 'Crítico', color: 'text-rose-700 bg-rose-50 border-rose-200', icon: XCircle };
});

// Lista de brechas (REQ RF-09)
const brechas = computed(() => {
  return Object.keys(auditData.responses).filter(id => 
    auditData.responses[id] === 'No cumple' || auditData.responses[id] === 'Cumple parcialmente'
  );
});

// Helpers
const getQuestionById = (id) => {
  const domain = Object.keys(questions).find(d => questions[d].some(q => q.id === id));
  const question = questions[domain].find(q => q.id === id);
  return { domain, question };
};

const resetAudit = () => {
  auditData.empresa = '';
  auditData.ruc = '';
  auditData.sector = '';
  auditData.tamano = '';
  auditData.responses = {};
  auditData.observaciones = {};
  isHistoryView.value = false;
  currentScreen.value = 'datos-empresa';
};

const viewHistoryDetail = (item) => {
  // Simulamos cargar una auditoría pasada
  auditData.empresa = item.empresa;
  auditData.sector = item.sector;
  // Para la demo visual, no llenamos todas las respuestas, solo mostramos la pantalla de resultados
  // En una app real, aquí haríamos un fetch de las respuestas de esa auditoría
  isHistoryView.value = true;
  currentScreen.value = 'resultados';
};
</script>

<template>
  <div class="min-h-screen bg-slate-50 font-sans text-slate-800">
    
    <div v-if="currentScreen === 'login'" class="min-h-screen flex flex-col items-center justify-center p-6 relative overflow-hidden">
      <div class="absolute top-0 left-0 w-full h-64 bg-gradient-to-br from-blue-700 to-indigo-900 z-0"></div>
      <div class="absolute top-10 right-10 w-64 h-64 bg-white/5 rounded-full blur-3xl z-0"></div>
      
      <div class="bg-white p-10 rounded-2xl shadow-xl w-full max-w-md z-10 border border-slate-100">
        <div class="text-center mb-10">
          <div class="w-20 h-20 bg-gradient-to-tr from-blue-600 to-indigo-600 rounded-xl mx-auto mb-6 flex items-center justify-center shadow-lg shadow-blue-500/30">
            <ShieldCheck class="text-white w-10 h-10" />
          </div>
          <h1 class="text-2xl font-bold text-slate-900 tracking-tight">AuditMYPE Secure</h1>
          <p class="text-slate-500 mt-2">Plataforma de Auditoría de Seguridad</p>
        </div>
        
        <div class="space-y-5">
          <div>
            <label class="block text-sm font-semibold text-slate-700 mb-2">Usuario</label>
            <div class="relative">
              <User class="absolute left-3 top-3 text-slate-400 w-5 h-5" />
              <input type="text" placeholder="admin@empresa.com" class="w-full pl-10 pr-4 py-3 bg-slate-50 border border-slate-200 rounded-lg focus:outline-none focus:ring-2 focus:ring-blue-500/50 focus:border-blue-500 transition-all" />
            </div>
          </div>
          
          <div>
            <label class="block text-sm font-semibold text-slate-700 mb-2">Contraseña</label>
            <div class="relative">
              <Lock class="absolute left-3 top-3 text-slate-400 w-5 h-5" />
              <input type="password" placeholder="••••••••" class="w-full pl-10 pr-4 py-3 bg-slate-50 border border-slate-200 rounded-lg focus:outline-none focus:ring-2 focus:ring-blue-500/50 focus:border-blue-500 transition-all" />
            </div>
          </div>
          
          <button 
            @click="currentScreen = 'panel'"
            class="w-full bg-blue-600 hover:bg-blue-700 text-white font-semibold py-3.5 rounded-lg shadow-lg shadow-blue-600/30 active:scale-[0.98] transition-all duration-200 mt-4"
          >
            Iniciar Sesión
          </button>
        </div>
        
        <p class="text-xs text-slate-400 text-center mt-8">Versión 1.0.0 Alpha • Uso interno</p>
      </div>
    </div>

    <div v-else class="min-h-screen flex flex-col">
      <header class="bg-white border-b border-slate-200 sticky top-0 z-30 shadow-sm">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-16 flex justify-between items-center">
          <div class="flex items-center gap-3 cursor-pointer" @click="currentScreen = 'panel'">
            <div class="w-8 h-8 bg-gradient-to-br from-blue-600 to-indigo-600 rounded-lg flex items-center justify-center">
              <ShieldCheck class="text-white w-5 h-5" />
            </div>
            <span class="font-bold text-lg text-slate-900 hidden sm:block">AuditMYPE</span>
          </div>
          
          <div class="flex items-center gap-4">
            <div class="hidden md:flex items-center gap-2 px-3 py-1.5 bg-slate-100 rounded-full">
              <div class="w-6 h-6 bg-slate-300 rounded-full flex items-center justify-center text-xs font-bold text-slate-600">JS</div>
              <span class="text-sm font-medium text-slate-600 pr-1">Juan Soto</span>
            </div>
            <button @click="currentScreen = 'login'" class="p-2 text-slate-500 hover:text-red-600 hover:bg-red-50 rounded-lg transition-colors" title="Cerrar sesión">
              <LogOut class="w-5 h-5" />
            </button>
          </div>
        </div>
      </header>

      <main v-if="currentScreen === 'panel'" class="flex-grow max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-8 w-full">
        <div class="mb-8">
          <h2 class="text-2xl font-bold text-slate-900">Panel Principal</h2>
          <p class="text-slate-500">Bienvenido de nuevo. ¿Qué deseas hacer hoy?</p>
        </div>
        
        <div class="grid md:grid-cols-2 gap-6">
          <div 
            @click="resetAudit"
            class="group bg-white p-8 rounded-2xl shadow-sm border border-slate-200 hover:shadow-xl hover:border-blue-500/50 cursor-pointer transition-all duration-300 relative overflow-hidden"
          >
            <div class="absolute top-0 right-0 p-8 opacity-10 group-hover:opacity-20 transition-opacity">
              <FileText class="w-32 h-32 text-blue-600" />
            </div>
            <div class="relative z-10">
              <div class="w-14 h-14 bg-blue-50 rounded-2xl flex items-center justify-center mb-6 group-hover:bg-blue-600 transition-colors duration-300">
                <FileText class="w-7 h-7 text-blue-600 group-hover:text-white transition-colors" />
              </div>
              <h3 class="text-xl font-bold text-slate-900 mb-2">Nueva Auditoría</h3>
              <p class="text-slate-500 mb-6 max-w-sm">Iniciar una nueva evaluación de seguridad para una MYPE según la norma ISO/IEC 27001.</p>
              <span class="inline-flex items-center text-blue-600 font-semibold group-hover:translate-x-1 transition-transform">
                Comenzar <ChevronRight class="w-4 h-4 ml-1" />
              </span>
            </div>
          </div>
          
          <div 
            @click="currentScreen = 'historial'"
            class="group bg-white p-8 rounded-2xl shadow-sm border border-slate-200 hover:shadow-xl hover:border-indigo-500/50 cursor-pointer transition-all duration-300 relative overflow-hidden"
          >
            <div class="absolute top-0 right-0 p-8 opacity-10 group-hover:opacity-20 transition-opacity">
              <History class="w-32 h-32 text-indigo-600" />
            </div>
            <div class="relative z-10">
              <div class="w-14 h-14 bg-indigo-50 rounded-2xl flex items-center justify-center mb-6 group-hover:bg-indigo-600 transition-colors duration-300">
                <History class="w-7 h-7 text-indigo-600 group-hover:text-white transition-colors" />
              </div>
              <h3 class="text-xl font-bold text-slate-900 mb-2">Historial de Auditorías</h3>
              <p class="text-slate-500 mb-6 max-w-sm">Consultar reportes anteriores, revisar cumplimiento histórico y descargar informes.</p>
              <span class="inline-flex items-center text-indigo-600 font-semibold group-hover:translate-x-1 transition-transform">
                Ver Historial <ChevronRight class="w-4 h-4 ml-1" />
              </span>
            </div>
          </div>
        </div>

        <div class="mt-10">
          <h3 class="text-sm font-semibold text-slate-500 uppercase tracking-wider mb-4">Actividad Reciente</h3>
          <div class="bg-white rounded-xl border border-slate-200 overflow-hidden">
            <div v-for="(audit, i) in mockHistory.slice(0,2)" :key="i" class="p-4 flex items-center justify-between border-b last:border-0 hover:bg-slate-50">
              <div class="flex items-center gap-4">
                <div class="w-10 h-10 rounded-full bg-slate-100 flex items-center justify-center text-slate-500">
                  <Building2 class="w-5 h-5" />
                </div>
                <div>
                  <p class="font-medium text-slate-900">{{ audit.empresa }}</p>
                  <p class="text-xs text-slate-500">{{ audit.fecha }} • {{ audit.sector }}</p>
                </div>
              </div>
              <div class="flex items-center gap-4">
                <span class="text-sm font-bold" :class="audit.cumplimiento > 50 ? 'text-emerald-600' : 'text-rose-600'">
                  {{ audit.cumplimiento }}%
                </span>
                <ChevronRight class="w-4 h-4 text-slate-400" />
              </div>
            </div>
          </div>
        </div>
      </main>

      <main v-else-if="currentScreen === 'datos-empresa'" class="flex-grow max-w-4xl mx-auto px-4 py-8 w-full">
        <button @click="currentScreen = 'panel'" class="flex items-center text-slate-500 hover:text-slate-800 mb-6 transition-colors">
          <ArrowLeft class="w-4 h-4 mr-2" /> Volver
        </button>
        
        <div class="bg-white rounded-2xl shadow-sm border border-slate-200 overflow-hidden">
          <div class="p-6 border-b border-slate-100 bg-slate-50/50 flex items-center justify-between">
            <div>
              <h2 class="text-xl font-bold text-slate-800">Datos de la MYPE</h2>
              <p class="text-sm text-slate-500">Paso 1 de 2: Información General</p>
            </div>
            <div class="w-10 h-10 rounded-full bg-blue-100 flex items-center justify-center text-blue-700 font-bold">1</div>
          </div>
          
          <div class="p-8 space-y-6">
            <div class="grid md:grid-cols-2 gap-6">
              <div class="col-span-2">
                <label class="block text-sm font-medium text-slate-700 mb-1">Nombre de la Empresa <span class="text-rose-500">*</span></label>
                <input v-model="auditData.empresa" type="text" class="w-full px-4 py-2 border border-slate-300 rounded-lg focus:ring-2 focus:ring-blue-500 focus:border-blue-500 outline-none transition-all" placeholder="Ej. Soluciones Digitales SAC" />
              </div>
              
              <div>
                <label class="block text-sm font-medium text-slate-700 mb-1">RUC (Opcional)</label>
                <input v-model="auditData.ruc" type="text" class="w-full px-4 py-2 border border-slate-300 rounded-lg focus:ring-2 focus:ring-blue-500 focus:border-blue-500 outline-none transition-all" placeholder="20..." />
              </div>
              
              <div>
                <label class="block text-sm font-medium text-slate-700 mb-1">Sector <span class="text-rose-500">*</span></label>
                <div class="relative">
                  <select v-model="auditData.sector" class="w-full px-4 py-2 border border-slate-300 rounded-lg focus:ring-2 focus:ring-blue-500 focus:border-blue-500 outline-none appearance-none bg-white">
                    <option value="" disabled>Seleccionar...</option>
                    <option value="Comercio">Comercio</option>
                    <option value="Servicios">Servicios</option>
                    <option value="Manufactura">Manufactura</option>
                    <option value="Tecnología">Tecnología</option>
                    <option value="Otro">Otro</option>
                  </select>
                  <div class="absolute inset-y-0 right-0 flex items-center px-2 pointer-events-none">
                    <svg class="w-4 h-4 text-slate-500" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M19 9l-7 7-7-7"></path></svg>
                  </div>
                </div>
              </div>
              
              <div>
                <label class="block text-sm font-medium text-slate-700 mb-1">Tamaño <span class="text-rose-500">*</span></label>
                <div class="relative">
                  <select v-model="auditData.tamano" class="w-full px-4 py-2 border border-slate-300 rounded-lg focus:ring-2 focus:ring-blue-500 focus:border-blue-500 outline-none appearance-none bg-white">
                    <option value="" disabled>Seleccionar...</option>
                    <option value="Micro">Micro Empresa (1-10)</option>
                    <option value="Pequeña">Pequeña Empresa (11-50)</option>
                  </select>
                   <div class="absolute inset-y-0 right-0 flex items-center px-2 pointer-events-none">
                    <svg class="w-4 h-4 text-slate-500" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M19 9l-7 7-7-7"></path></svg>
                  </div>
                </div>
              </div>

               <div>
                <label class="block text-sm font-medium text-slate-700 mb-1">Responsable TI (Opcional)</label>
                <input v-model="auditData.responsable" type="text" class="w-full px-4 py-2 border border-slate-300 rounded-lg focus:ring-2 focus:ring-blue-500 focus:border-blue-500 outline-none transition-all" />
              </div>
            </div>
            
            <div class="pt-6 border-t border-slate-100 flex justify-end gap-3">
              <button @click="currentScreen = 'panel'" class="px-6 py-2.5 rounded-lg text-slate-600 hover:bg-slate-100 font-medium transition-colors">Cancelar</button>
              <button 
                @click="currentScreen = 'checklist'" 
                :disabled="!auditData.empresa || !auditData.sector"
                class="px-6 py-2.5 rounded-lg bg-blue-600 text-white hover:bg-blue-700 disabled:opacity-50 disabled:cursor-not-allowed font-medium shadow-md shadow-blue-500/20 transition-all"
              >
                Continuar al Checklist
              </button>
            </div>
          </div>
        </div>
      </main>

      <main v-else-if="currentScreen === 'checklist'" class="flex-grow max-w-6xl mx-auto px-4 py-8 w-full">
        <div class="flex flex-col md:flex-row md:items-center justify-between gap-4 mb-6">
          <div>
             <button @click="currentScreen = 'datos-empresa'" class="text-xs text-slate-500 hover:text-blue-600 mb-1 flex items-center gap-1">
               <ArrowLeft class="w-3 h-3"/> Editar datos empresa
             </button>
            <h2 class="text-2xl font-bold text-slate-900">{{ auditData.empresa || 'Empresa' }}</h2>
            <div class="flex items-center gap-2 mt-1">
              <span class="px-2 py-0.5 bg-slate-100 border border-slate-200 rounded text-xs text-slate-600 font-medium uppercase">{{ auditData.sector }}</span>
              <span class="text-xs text-slate-400">Auditoría en curso</span>
            </div>
          </div>
          
          <div class="bg-white p-4 rounded-xl shadow-sm border border-slate-200 w-full md:w-80">
            <div class="flex justify-between items-end mb-2">
              <span class="text-sm font-semibold text-slate-700">Progreso Global</span>
              <span class="text-2xl font-bold text-blue-600 leading-none">{{ results.progress }}%</span>
            </div>
            <div class="w-full bg-slate-100 rounded-full h-2.5 overflow-hidden">
              <div class="bg-blue-600 h-2.5 rounded-full transition-all duration-500 ease-out" :style="{ width: `${results.progress}%` }"></div>
            </div>
          </div>
        </div>
        
        <div class="flex flex-col lg:flex-row gap-6">
          <div class="w-full lg:w-64 flex-shrink-0">
            <div class="bg-white rounded-xl shadow-sm border border-slate-200 overflow-hidden sticky top-24">
              <div class="p-4 bg-slate-50 border-b border-slate-200">
                <h3 class="font-bold text-slate-700">Dominios ISO</h3>
              </div>
              <div class="flex lg:flex-col overflow-x-auto lg:overflow-visible">
                <button
                  v-for="(domainQuestions, domain) in questions"
                  :key="domain"
                  @click="currentDomain = domain"
                  class="flex items-center justify-between w-full p-4 text-left border-b border-slate-50 last:border-0 hover:bg-slate-50 transition-colors relative whitespace-nowrap"
                  :class="currentDomain === domain ? 'bg-blue-50 text-blue-700 font-medium' : 'text-slate-600'"
                >
                  <div class="flex items-center gap-3">
                    <div class="w-2 h-2 rounded-full" :class="currentDomain === domain ? 'bg-blue-600' : 'bg-slate-300'"></div>
                    {{ domain }}
                  </div>
                  <span class="text-xs ml-2 bg-white px-1.5 py-0.5 rounded border" :class="currentDomain === domain ? 'border-blue-200 text-blue-600' : 'border-slate-200 text-slate-400'">
                    {{ domainQuestions.filter(q => auditData.responses[q.id]).length }}/{{ domainQuestions.length }}
                  </span>
                  
                  <div v-if="currentDomain === domain" class="absolute left-0 top-0 bottom-0 w-1 bg-blue-600"></div>
                </button>
              </div>
            </div>
          </div>
          
          <div class="flex-grow space-y-6">
            <div 
              v-for="(q, idx) in questions[currentDomain]" 
              :key="q.id" 
              class="bg-white p-6 rounded-xl shadow-sm border border-slate-200 transition-all hover:shadow-md"
              :class="{'border-l-4 border-l-blue-500': !auditData.responses[q.id], 'border-l-4 border-l-emerald-500': auditData.responses[q.id]}"
            >
              <div class="flex justify-between items-start mb-4">
                <h4 class="text-base font-medium text-slate-800 pr-4 leading-relaxed">
                  <span class="text-slate-400 font-normal mr-1">{{ q.id }}</span> {{ q.text }}
                </h4>
              </div>
              
              <div class="grid grid-cols-2 md:grid-cols-4 gap-3 mb-4">
                <label 
                  v-for="option in ['Cumple', 'Cumple parcialmente', 'No cumple', 'No aplica']" 
                  :key="option" 
                  class="cursor-pointer relative"
                >
                  <input type="radio" :name="q.id" :value="option" v-model="auditData.responses[q.id]" class="peer sr-only" />
                  <div class="p-3 text-center text-sm rounded-lg border border-slate-200 bg-slate-50 text-slate-600 peer-checked:font-semibold peer-checked:ring-2 peer-checked:ring-offset-1 transition-all
                    peer-checked:bg-white
                    peer-checked:border-transparent
                    "
                    :class="{
                      'peer-checked:ring-emerald-500 peer-checked:text-emerald-700': option === 'Cumple',
                      'peer-checked:ring-amber-500 peer-checked:text-amber-700': option === 'Cumple parcialmente',
                      'peer-checked:ring-rose-500 peer-checked:text-rose-700': option === 'No cumple',
                      'peer-checked:ring-slate-500 peer-checked:text-slate-700': option === 'No aplica'
                    }"
                  >
                    {{ option }}
                  </div>
                </label>
              </div>
              
              <div class="relative">
                <textarea 
                  v-model="auditData.observaciones[q.id]" 
                  rows="1" 
                  placeholder="Añadir observación..." 
                  class="w-full px-4 py-2 text-sm bg-slate-50 border border-slate-200 rounded-lg focus:ring-2 focus:ring-blue-500/50 focus:border-blue-500 outline-none resize-none focus:bg-white transition-all"
                ></textarea>
              </div>
            </div>
            
            <div class="flex justify-between items-center pt-4 sticky bottom-0 bg-slate-50/90 backdrop-blur-sm p-4 border-t border-slate-200 lg:static lg:bg-transparent lg:border-0 lg:p-0 z-20">
               <button class="text-slate-500 hover:text-slate-800 font-medium px-4">Guardar Borrador</button>
               <button 
                  @click="currentScreen = 'resultados'"
                  class="bg-blue-600 hover:bg-blue-700 text-white px-8 py-3 rounded-lg shadow-lg shadow-blue-600/20 font-semibold transition-all flex items-center gap-2"
               >
                 Finalizar Auditoría <ChevronRight class="w-4 h-4" />
               </button>
            </div>
          </div>
        </div>
      </main>

      <main v-else-if="currentScreen === 'resultados'" class="flex-grow max-w-6xl mx-auto px-4 py-8 w-full">
        <div class="flex flex-col sm:flex-row justify-between items-start sm:items-center mb-8 gap-4">
          <div>
            <h1 class="text-3xl font-bold text-slate-900">Resultados de Auditoría</h1>
            <p class="text-slate-500 mt-1 flex items-center gap-2">
              <Building2 class="w-4 h-4"/> {{ auditData.empresa }} 
              <span class="text-slate-300">|</span> 
              <span class="text-sm bg-slate-100 px-2 py-0.5 rounded">{{ new Date().toLocaleDateString() }}</span>
            </p>
          </div>
          <div class="flex gap-3">
             <button v-if="isHistoryView" @click="currentScreen = 'historial'" class="px-4 py-2 border border-slate-300 rounded-lg text-slate-600 hover:bg-slate-50 font-medium">Volver al Historial</button>
             <button v-else @click="currentScreen = 'panel'" class="px-4 py-2 border border-slate-300 rounded-lg text-slate-600 hover:bg-slate-50 font-medium">Volver al Panel</button>
             
             <button class="px-4 py-2 bg-slate-900 text-white rounded-lg hover:bg-slate-800 font-medium flex items-center gap-2 shadow-lg shadow-slate-900/20">
               <Download class="w-4 h-4" /> Exportar PDF
             </button>
          </div>
        </div>
        
        <div class="grid md:grid-cols-3 gap-6 mb-8">
          <div class="bg-white p-6 rounded-2xl shadow-sm border border-slate-200 flex flex-col items-center text-center relative overflow-hidden">
            <div class="absolute top-0 w-full h-1 bg-blue-500"></div>
            <h3 class="text-slate-500 font-medium mb-4">Cumplimiento Global</h3>
            <div class="relative w-32 h-32 flex items-center justify-center">
              <svg class="w-full h-full transform -rotate-90">
                <circle cx="64" cy="64" r="56" stroke="currentColor" stroke-width="12" fill="transparent" class="text-slate-100" />
                <circle cx="64" cy="64" r="56" stroke="currentColor" stroke-width="12" fill="transparent" 
                  :class="results.total >= 70 ? 'text-emerald-500' : (results.total >= 40 ? 'text-amber-500' : 'text-rose-500')"
                  :stroke-dasharray="351.86" 
                  :stroke-dashoffset="351.86 - (351.86 * results.total) / 100" 
                  class="transition-all duration-1000 ease-out"
                />
              </svg>
              <span class="absolute text-3xl font-bold text-slate-800">{{ results.total }}%</span>
            </div>
          </div>
          
          <div class="bg-white p-6 rounded-2xl shadow-sm border border-slate-200 flex flex-col items-center justify-center text-center relative overflow-hidden">
             <div class="absolute top-0 w-full h-1" :class="results.total >= 70 ? 'bg-emerald-500' : (results.total >= 40 ? 'bg-amber-500' : 'bg-rose-500')"></div>
            <h3 class="text-slate-500 font-medium mb-4">Nivel de Riesgo</h3>
            <component :is="riskInfo.icon" class="w-16 h-16 mb-2" :class="riskInfo.color.split(' ')[0]" />
            <div class="px-4 py-1.5 rounded-full text-sm font-bold border mb-1" :class="riskInfo.color">
              {{ riskInfo.level }}
            </div>
            <p class="text-xs text-slate-400 mt-2">{{ riskInfo.label }}</p>
          </div>
          
          <div class="bg-white p-6 rounded-2xl shadow-sm border border-slate-200 flex flex-col justify-center relative overflow-hidden">
            <div class="absolute top-0 w-full h-1 bg-indigo-500"></div>
            <h3 class="text-slate-500 font-medium mb-4 text-center md:text-left">Análisis por Dominio</h3>
            <div class="space-y-4 w-full">
              <div v-for="d in results.byDomain" :key="d.domain">
                <div class="flex justify-between text-xs font-semibold text-slate-700 mb-1">
                  <span>{{ d.domain }}</span>
                  <span>{{ d.percentage }}%</span>
                </div>
                <div class="w-full bg-slate-100 rounded-full h-2">
                  <div 
                    class="h-2 rounded-full transition-all duration-1000" 
                    :class="d.percentage >= 70 ? 'bg-emerald-500' : (d.percentage >= 40 ? 'bg-amber-500' : 'bg-rose-500')"
                    :style="{ width: `${d.percentage}%` }"
                  ></div>
                </div>
              </div>
            </div>
          </div>
        </div>

        <div class="bg-white rounded-2xl shadow-sm border border-slate-200 overflow-hidden mb-8">
          <div class="p-6 border-b border-slate-100 flex justify-between items-center bg-slate-50/50">
            <h3 class="font-bold text-lg text-slate-800 flex items-center gap-2">
              <AlertCircle class="w-5 h-5 text-rose-500"/> Brechas Identificadas
            </h3>
            <span class="bg-rose-100 text-rose-700 text-xs font-bold px-2 py-1 rounded-full">{{ brechas.length }} hallazgos</span>
          </div>
          
          <div v-if="brechas.length > 0">
             <div class="overflow-x-auto">
              <table class="w-full text-sm text-left">
                <thead class="bg-slate-50 text-slate-500 font-medium">
                  <tr>
                    <th class="px-6 py-3">Dominio</th>
                    <th class="px-6 py-3 w-1/2">Control / Pregunta</th>
                    <th class="px-6 py-3">Estado</th>
                    <th class="px-6 py-3">Observación</th>
                  </tr>
                </thead>
                <tbody class="divide-y divide-slate-100">
                  <tr v-for="id in brechas" :key="id" class="hover:bg-slate-50/50">
                    <td class="px-6 py-4 font-medium text-slate-700">{{ getQuestionById(id).domain }}</td>
                    <td class="px-6 py-4 text-slate-600">{{ getQuestionById(id).question.text }}</td>
                    <td class="px-6 py-4">
                      <span class="inline-flex items-center px-2.5 py-0.5 rounded-full text-xs font-medium"
                        :class="auditData.responses[id] === 'No cumple' ? 'bg-rose-100 text-rose-800' : 'bg-amber-100 text-amber-800'">
                        {{ auditData.responses[id] }}
                      </span>
                    </td>
                    <td class="px-6 py-4 text-slate-500 italic">{{ auditData.observaciones[id] || '-' }}</td>
                  </tr>
                </tbody>
              </table>
            </div>
          </div>
          <div v-else class="p-12 text-center text-slate-500 flex flex-col items-center">
             <CheckCircle2 class="w-12 h-12 text-emerald-300 mb-2" />
             <p>No se encontraron brechas críticas. ¡Excelente trabajo!</p>
          </div>
        </div>
      </main>

      <main v-else-if="currentScreen === 'historial'" class="flex-grow max-w-6xl mx-auto px-4 py-8 w-full">
         <div class="flex items-center justify-between mb-8">
            <h1 class="text-2xl font-bold text-slate-900">Historial de Auditorías</h1>
            <button @click="currentScreen = 'panel'" class="text-sm text-slate-500 hover:text-blue-600 font-medium">Volver al Panel</button>
         </div>

         <div class="bg-white rounded-2xl shadow-sm border border-slate-200 overflow-hidden">
            <div class="overflow-x-auto">
              <table class="w-full text-sm text-left">
                <thead class="bg-slate-50 text-slate-500 font-medium border-b border-slate-200">
                  <tr>
                    <th class="px-6 py-4">Fecha</th>
                    <th class="px-6 py-4">Empresa</th>
                    <th class="px-6 py-4">Sector</th>
                    <th class="px-6 py-4">Cumplimiento</th>
                    <th class="px-6 py-4">Riesgo</th>
                    <th class="px-6 py-4 text-right">Acciones</th>
                  </tr>
                </thead>
                <tbody class="divide-y divide-slate-100">
                  <tr v-for="(item, idx) in mockHistory" :key="idx" class="hover:bg-slate-50 transition-colors group">
                    <td class="px-6 py-4 text-slate-600 font-mono">{{ item.fecha }}</td>
                    <td class="px-6 py-4 font-medium text-slate-900">{{ item.empresa }}</td>
                    <td class="px-6 py-4 text-slate-500">
                      <span class="inline-flex items-center gap-1.5 px-2 py-1 rounded-md bg-slate-100 border border-slate-200 text-xs">
                        {{ item.sector }}
                      </span>
                    </td>
                    <td class="px-6 py-4">
                      <div class="flex items-center gap-2">
                        <div class="w-16 h-1.5 bg-slate-100 rounded-full overflow-hidden">
                           <div class="h-full rounded-full" :style="{width: `${item.cumplimiento}%`}" :class="item.cumplimiento >= 70 ? 'bg-emerald-500' : 'bg-rose-500'"></div>
                        </div>
                        <span class="font-bold text-slate-700">{{ item.cumplimiento }}%</span>
                      </div>
                    </td>
                    <td class="px-6 py-4">
                      <span class="inline-flex items-center px-2.5 py-0.5 rounded-full text-xs font-medium border"
                        :class="{
                          'bg-emerald-50 text-emerald-700 border-emerald-200': item.riesgo === 'Bajo',
                          'bg-amber-50 text-amber-700 border-amber-200': item.riesgo === 'Medio',
                          'bg-rose-50 text-rose-700 border-rose-200': item.riesgo === 'Alto',
                        }">
                        {{ item.riesgo }}
                      </span>
                    </td>
                    <td class="px-6 py-4 text-right">
                       <button @click="viewHistoryDetail(item)" class="text-blue-600 hover:text-blue-800 font-medium text-xs uppercase tracking-wide opacity-0 group-hover:opacity-100 transition-opacity">
                         Ver Reporte
                       </button>
                    </td>
                  </tr>
                </tbody>
              </table>
            </div>
            <div class="bg-slate-50 px-6 py-3 border-t border-slate-200 text-xs text-slate-400 text-center">
              Mostrando últimos 3 registros
            </div>
         </div>
      </main>

    </div>
  </div>
</template>

<style>
/* Animaciones y utilidades extra que Tailwind a veces purga si no son explícitas */
@keyframes fadeIn {
  from { opacity: 0; transform: translateY(10px); }
  to { opacity: 1; transform: translateY(0); }
}

main {
  animation: fadeIn 0.4s ease-out;
}
</style>