<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Simiochat v7.0 Enterprise Interface</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600;700&family=Fira+Code:wght@400;500&display=swap" rel="stylesheet">
    <style>
        body { font-family: 'Inter', sans-serif; }
        code, pre { font-family: 'Fira Code', monospace; }
        ::-webkit-scrollbar { width: 6px; }
        ::-webkit-scrollbar-track { background: #0f172a; }
        ::-webkit-scrollbar-thumb { background: #334155; border-radius: 3px; }
        ::-webkit-scrollbar-thumb:hover { background: #475569; }
    </style>
</head>
<body class="bg-slate-950 text-slate-100 h-screen flex overflow-hidden">

    <!-- BARRA LATERAL -->
    <aside class="w-72 bg-slate-900 border-r border-slate-800 flex flex-col justify-between hidden md:flex shrink-0">
        <div class="p-4">
            <div class="flex items-center space-x-3 mb-6 px-2">
                <div class="w-9 h-9 rounded-xl bg-indigo-600 flex items-center justify-center shadow-lg shadow-indigo-500/30">
                    <svg class="w-5 h-5 text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                        <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9.75 17L9 20l-1 1h8l-1-1-.75-3M3 13h18M5 17h14a2 2 0 002-2V5a2 2 0 00-2-2H5a2 2 0 00-2 2v10a2 2 0 002 2z"></path>
                    </svg>
                </div>
                <div>
                    <h1 class="font-bold text-base tracking-wide text-white">Simiochat</h1>
                    <span class="text-[10px] font-semibold tracking-wider text-indigo-400 uppercase bg-indigo-950 px-2 py-0.5 rounded-full border border-indigo-800">v7.0 Enterprise</span>
                </div>
            </div>

            <button onclick="createNewChat()" class="w-full bg-indigo-600 hover:bg-indigo-500 text-white font-medium py-2.5 px-4 rounded-xl flex items-center justify-center space-x-2 transition shadow-lg shadow-indigo-600/20 active:scale-[0.98]">
                <svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 4v16m8-8H4"></path></svg>
                <span>Nueva Conversación</span>
            </button>
        </div>

        <div class="p-4 border-t border-slate-800 bg-slate-900/50">
            <div class="flex items-center space-x-3">
                <div class="w-9 h-9 rounded-full bg-slate-800 border border-slate-700 flex items-center justify-center font-semibold text-slate-200 text-xs">
                    ADMIN
                </div>
                <div>
                    <p class="text-sm font-medium text-slate-200">Administrador</p>
                    <p class="text-xs text-slate-500">Producción Real</p>
                </div>
            </div>
        </div>
    </aside>

    <!-- ÁREA PRINCIPAL -->
    <main class="flex-1 flex flex-col justify-between h-full bg-slate-950 relative">
        <header class="border-b border-slate-800/80 p-4 px-6 flex justify-between items-center bg-slate-950/80 backdrop-blur z-10">
            <h2 class="text-base font-semibold text-slate-200">Sistema Agéntico Multimodal</h2>
            <span class="text-xs bg-emerald-500/10 text-emerald-400 border border-emerald-500/20 px-3 py-1 rounded-full flex items-center space-x-1.5 font-medium">
                <span class="w-2 h-2 rounded-full bg-emerald-400 animate-pulse"></span>
                <span>Agente Activo</span>
            </span>
        </header>

        <!-- VENTANA DE CHAT -->
        <div id="chat-container" class="flex-1 overflow-y-auto p-4 md:p-6 space-y-6 max-w-4xl mx-auto w-full">
            <div class="flex space-x-4">
                <div class="w-9 h-9 rounded-xl bg-indigo-600 flex items-center justify-center shrink-0 shadow-lg shadow-indigo-600/20">
                    <svg class="w-5 h-5 text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M13 10V3L4 14h7v7l9-11h-7z"></path></svg>
                </div>
                <div class="space-y-3 max-w-3xl">
                    <div class="bg-slate-900 border border-slate-800 p-4 rounded-2xl text-slate-200 text-sm leading-relaxed shadow-sm">
                        <p class="font-medium text-slate-100 mb-1">Entorno Simiochat v7.0 Preparado.</p>
                        <p class="text-slate-400">Escribe tu mensaje para comenzar a interactuar con la IA en tiempo real.</p>
                    </div>
                </div>
            </div>
        </div>

        <!-- ÁREA DE ENTRADA DE TEXTO -->
        <div class="p-4 md:p-6 border-t border-slate-800/80 bg-slate-950">
            <div class="max-w-4xl mx-auto relative bg-slate-900 border border-slate-800 rounded-2xl focus-within:border-indigo-500/80 focus-within:ring-1 focus-within:ring-indigo-500/80 transition p-2">
                <textarea id="user-input" rows="1" placeholder="Escribe tu mensaje o instrucción al agente..." 
                    class="w-full bg-transparent text-slate-100 rounded-xl pl-3 pr-28 py-2 focus:outline-none resize-none text-sm placeholder-slate-500"></textarea>

                <div class="absolute right-3 bottom-3 flex items-center space-x-1.5">
                    <button onclick="sendMessage()" class="bg-indigo-600 hover:bg-indigo-500 text-white w-8 h-8 rounded-lg flex items-center justify-center transition shadow-md shadow-indigo-600/30 active:scale-95">
                        <svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M5 10l7-7m0 0l7 7m-7-7v18"></path></svg>
                    </button>
                </div>
            </div>
        </div>
    </main>

    <!-- SCRIPT DE CONEXIÓN CON IA -->
    <script>
        async function sendMessage() {
            const input = document.getElementById('user-input');
            const chatContainer = document.getElementById('chat-container');
            const message = input.value.trim();

            if (!message) return;

            // 1. Dibujar mensaje del usuario
            chatContainer.innerHTML += `
                <div class="flex space-x-4 justify-end">
                    <div class="bg-indigo-600 p-4 rounded-2xl max-w-2xl text-white text-sm leading-relaxed shadow-sm">
                        ${message}
                    </div>
                </div>
            `;

            input.value = '';
            chatContainer.scrollTop = chatContainer.scrollHeight;

            // 2. Indicador de procesando
            const loadingId = 'loading-' + Date.now();
            chatContainer.innerHTML += `
                <div id="${loadingId}" class="flex space-x-4">
                    <div class="w-9 h-9 rounded-xl bg-indigo-600 flex items-center justify-center shrink-0">
                        <svg class="w-5 h-5 text-white animate-spin" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M4 4v5h.582m15.356 2A8.001 8.001 0 004.582 9m0 0H9m11 11v-5h-.581m0 0a8.003 8.003 0 01-15.357-2m15.357 2H15"></path></svg>
                    </div>
                    <div class="bg-slate-900 border border-slate-800 p-4 rounded-2xl max-w-2xl text-slate-400 text-sm italic">
                        Procesando respuesta...
                    </div>
                </div>
            `;
            chatContainer.scrollTop = chatContainer.scrollHeight;

            // 3. Petición a servidor/API
            const API_KEY = "TU_API_KEY_AQUI"; // Clave de acceso a la API

            try {
                const response = await fetch(`https://generativelanguage.googleapis.com/v1beta/models/gemini-2.5-flash:generateContent?key=${API_KEY}`, {
                    method: 'POST',
                    headers: { 'Content-Type': 'application/json' },
                    body: JSON.stringify({ contents: [{ parts: [{ text: message }] }] })
                });

                const data = await response.json();
                const aiResponse = data.candidates[0].content.parts[0].text;

                document.getElementById(loadingId).outerHTML = `
                    <div class="flex space-x-4">
                        <div class="w-9 h-9 rounded-xl bg-indigo-600 flex items-center justify-center shrink-0 shadow-lg shadow-indigo-600/20">
                            <svg class="w-5 h-5 text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M13 10V3L4 14h7v7l9-11h-7z"></path></svg>
                        </div>
                        <div class="bg-slate-900 border border-slate-800 p-4 rounded-2xl max-w-2xl text-slate-200 text-sm leading-relaxed shadow-sm">
                            ${aiResponse.replace(/\n/g, '<br>')}
                        </div>
                    </div>
                `;
            } catch (error) {
                document.getElementById(loadingId).outerHTML = `
                    <div class="flex space-x-4">
                        <div class="bg-rose-900/50 border border-rose-800 p-4 rounded-2xl text-rose-200 text-sm">
                            Atención: Inserta una API Key válida en el código para activar la IA.
                        </div>
                    </div>
                `;
            }
            chatContainer.scrollTop = chatContainer.scrollHeight;
        }

        function createNewChat() {
            location.reload();
        }
    </script>
</body>
</html>
