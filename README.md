<!doctype html>
<html lang="es">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1" />
  <title>SalesFlow Agency — Embudo B2B en 14 días</title>
  <meta name="description" content="Automatiza el 90% de tu proceso comercial con n8n + IA. Implementamos un embudo B2B listo en 14 días. Agenda tu diagnóstico." />
  <link rel="icon" href="/favicon.ico" />
  <!-- GTM: pega aquí tu snippet si lo tienes (opcional) -->
  <script src="https://cdn.tailwindcss.com"></script>
  <!-- Calendly CSS -->
  <link href="https://assets.calendly.com/assets/external/widget.css" rel="stylesheet">
  <style>
    .input{ @apply border border-slate-300 rounded-xl p-3 w-full bg-white; }
    .label{ @apply text-sm text-slate-600; }
    .btn{ @apply inline-flex items-center justify-center px-5 py-3 rounded-xl font-semibold; }
    .btn-primary{ @apply bg-indigo-600 text-white; }
    .btn-primary:hover{ @apply bg-indigo-700; }
    .card{ @apply bg-white rounded-2xl shadow p-6; }
  </style>
</head>
<body class="bg-slate-50 text-slate-900">
  <header class="max-w-7xl mx-auto px-6 py-6 flex items-center justify-between">
    <div class="flex items-center gap-3">
      <div class="w-9 h-9 rounded-xl bg-indigo-600"></div>
      <span class="font-bold">SalesFlow Agency</span>
    </div>
    <nav class="hidden md:flex gap-6 text-sm text-slate-600">
      <a href="#como" class="hover:text-slate-900">Cómo funciona</a>
      <a href="#form" class="hover:text-slate-900">Diagnóstico</a>
      <a href="#agendar" class="hover:text-slate-900">Agenda</a>
    </nav>
  </header>

  <section class="max-w-7xl mx-auto px-6 pt-8 pb-2">
    <div class="grid md:grid-cols-2 gap-10 items-center">
      <div>
        <h1 class="text-4xl md:text-5xl font-extrabold leading-tight">Embudo B2B listo en 14 días</h1>
        <p class="mt-4 text-lg text-slate-700">Automatiza el 90% de tu proceso comercial con <strong>n8n + IA</strong>. Integramos CRM, email y WhatsApp para generar pipeline predecible.</p>
        <div class="mt-6 flex gap-3">
          <a href="#form" class="btn btn-primary">Agenda tu diagnóstico</a>
          <a href="#como" class="btn border border-slate-300">Ver cómo funciona</a>
        </div>
        <p class="mt-3 text-xs text-slate-500">Time-to-Value &lt; 14 días · Integración con HubSpot/Pipedrive, Calendly, MailerLite/Brevo, WhatsApp, Airtable</p>
      </div>
      <div class="card">
        <h3 class="text-lg font-semibold">¿Qué automatizamos?</h3>
        <ul class="mt-3 grid grid-cols-2 gap-2 text-sm text-slate-700 list-disc pl-5">
          <li>Captura &amp; formularios</li>
          <li>Enriquecimiento de leads</li>
          <li>Lead scoring</li>
          <li>Nurtures por email</li>
          <li>Recordatorios WhatsApp</li>
          <li>Agenda con Calendly</li>
          <li>CRM &amp; deals</li>
          <li>Dashboards</li>
        </ul>
      </div>
    </div>
  </section>

  <section id="como" class="max-w-7xl mx-auto px-6 py-12">
    <div class="grid md:grid-cols-4 gap-6">
      <div class="card"><h4 class="font-semibold">Día 1–3</h4><p class="text-sm mt-2">ICP, mensajes y arquitectura del funnel.</p></div>
      <div class="card"><h4 class="font-semibold">Día 4–7</h4><p class="text-sm mt-2">Landing, formularios e integraciones n8n.</p></div>
      <div class="card"><h4 class="font-semibold">Día 8–11</h4><p class="text-sm mt-2">Secuencias outbound y campañas Search.</p></div>
      <div class="card"><h4 class="font-semibold">Día 12–14</h4><p class="text-sm mt-2">QA, lanzamiento y dashboard.</p></div>
    </div>
  </section>

  <section id="form" class="max-w-3xl mx-auto px-6 pb-4">
    <div class="card">
      <h2 class="text-2xl font-bold">Cuéntanos sobre tu empresa</h2>
      <p class="text-slate-600 mt-1">Rellena el formulario y, al enviarlo, podrás <strong>agendar tu diagnóstico</strong>.</p>

      <!--
        IMPORTANTE: Reemplaza YOUR_N8N_WEBHOOK_URL por la URL del Webhook de n8n (modo Producción), por ejemplo:
        https://tu-n8n.com/webhook/salesflow-intake
      -->
      <form id="qualifyForm" action="YOUR_N8N_WEBHOOK_URL" method="post" class="mt-6 grid gap-4">
        <div>
          <label class="label">Nombre</label>
          <input class="input" name="name" required />
        </div>
        <div>
          <label class="label">Email</label>
          <input class="input" type="email" name="email" required />
        </div>
        <div>
          <label class="label">Empresa</label>
          <input class="input" name="company" required />
        </div>
        <div>
          <label class="label">Web o LinkedIn</label>
          <input class="input" name="website" />
        </div>
        <div class="grid md:grid-cols-3 gap-4">
          <div>
            <label class="label">Tamaño</label>
            <select class="input" name="employees" required>
              <option value="">Selecciona…</option>
              <option>1–10</option>
              <option>11–50</option>
              <option>51–200</option>
              <option>200+</option>
            </select>
          </div>
          <div>
            <label class="label">Rol</label>
            <select class="input" name="role" required>
              <option value="">Selecciona…</option>
              <option>CEO</option>
              <option>Ventas</option>
              <option>Marketing</option>
              <option>Ops</option>
              <option>Otro</option>
            </select>
          </div>
          <div>
            <label class="label">Presupuesto</label>
            <select class="input" name="budget" required>
              <option value="">Selecciona…</option>
              <option>≤2k</option>
              <option>2–5k</option>
              <option>5–10k</option>
              <option>&gt;10k</option>
            </select>
          </div>
        </div>

        <!-- UTM y consentimiento -->
        <input type="hidden" name="utm_source" />
        <input type="hidden" name="utm_medium" />
        <input type="hidden" name="utm_campaign" />
        <input type="hidden" name="source" value="landing" />

        <label class="flex items-center gap-2 text-sm text-slate-600">
          <input type="checkbox" name="whatsapp_optin" />
          Acepto recibir recordatorios por WhatsApp (opcional)
        </label>
        <label class="flex items-center gap-2 text-sm text-slate-600">
          <input type="checkbox" required /> Acepto la Política de Privacidad
        </label>

        <button class="btn btn-primary" type="submit">Enviar y agendar</button>
        <p id="formMsg" class="text-sm text-slate-600 hidden">Guardando tus datos…</p>
      </form>
    </div>
  </section>

  <section id="agendar" class="max-w-5xl mx-auto px-6 pb-16">
    <div class="card">
      <h2 class="text-2xl font-bold">Agenda tu diagnóstico</h2>
      <p class="text-slate-600 mt-1">Elige el horario que prefieras:</p>
      <!-- Reemplaza YOUR_CALENDLY_URL con tu enlace de evento, p. ej. https://calendly.com/tu-usuario/diagnostico-20min -->
      <div class="calendly-inline-widget mt-4" data-url="YOUR_CALENDLY_URL" style="min-width:320px;height:700px;"></div>
    </div>
  </section>

  <!-- Calendly JS -->
  <script src="https://assets.calendly.com/assets/external/widget.js" async></script>

  <script>
    // Completa campos UTM automáticamente si existen en la URL
    (function() {
      const params = new URLSearchParams(window.location.search);
      const form = document.getElementById('qualifyForm');
      if(!form) return;
      ['utm_source','utm_medium','utm_campaign'].forEach(k => {
        if(params.get(k)) form.querySelector(`[name="${k}"]`).value = params.get(k);
      });

      // Envío con fetch para evitar recarga y mostrar Calendly
      form.addEventListener('submit', async (e) => {
        e.preventDefault();
        const msg = document.getElementById('formMsg');
        msg.classList.remove('hidden');
        try {
          const formData = new FormData(form);
          const res = await fetch(form.action, { method: 'POST', body: formData });
          if(res.ok){
            msg.textContent = '¡Datos guardados! Ahora agenda tu diagnóstico debajo.';
            document.getElementById('agendar').scrollIntoView({ behavior: 'smooth' });
          } else {
            msg.textContent = 'Hubo un problema al guardar. Intenta de nuevo o contacta soporte.';
          }
        } catch(err){
          msg.textContent = 'Error de conexión. Revisa tu red e inténtalo de nuevo.';
        }
      });
    })();
  </script>
</body>
</html>
