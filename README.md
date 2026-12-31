# Jarvis-mobile-
Jarvis para celular 
<!DOCTYPE html>
<html lang="pt-BR">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>JARVIS</title>
<style>
  body {
    margin: 0; background: #050b14; color: #4fd8ff; font-family: sans-serif;
    display: flex; flex-direction: column; align-items: center;
    height: 100vh; height: 100dvh; padding-top: 20px; box-sizing: border-box;
  }
  #orb {
    width: 150px; height: 150px; border-radius: 50%; border: 3px solid #4fd8ff;
    box-shadow: 0 0 30px #4fd8ff; display: flex; align-items: center; justify-content: center;
    font-size: 18px; cursor: pointer; transition: all .3s; user-select: none; flex-shrink: 0;
  }
  #orb.ouvindo { box-shadow: 0 0 70px #4fd8ff; transform: scale(1.1); }
  #cam {
    display: none; width: 90%; max-height: 40vh; border-radius: 12px;
    border: 1px solid #4fd8ff; margin-top: 15px; background: #000;
  }
  #botoesCam { display: none; margin-top: 8px; }
  #botoesCam button {
    background: #0b1a2b; color: #4fd8ff; border: 1px solid #4fd8ff;
    border-radius: 8px; padding: 10px 18px; font-size: 15px; margin: 0 5px;
  }
  #log {
    margin-top: 15px; width: 90%; flex: 1; min-height: 80px; overflow-y: auto; font-size: 15px;
  }
  #log p { margin: 6px 0; }
  #log img { width: 100%; border-radius: 8px; margin: 6px 0; border: 1px solid #4fd8ff; }
  #texto {
    width: 85%; padding: 12px; margin: 10px 0 20px; background: #0b1a2b; color: #4fd8ff;
    border: 1px solid #4fd8ff; border-radius: 8px; font-size: 16px;
  }
</style>
</head>
<body>
<div id="orb">TOQUE</div>
<video id="cam" autoplay playsinline muted></video>
<div id="botoesCam">
  <button onclick="tirarFoto()">Tirar foto</button>
  <button onclick="fecharCamera()">Fechar câmera</button>
</div>
<div id="log"></div>
<input id="texto" placeholder="Ou digite um comando..." onkeydown="if(event.key==='Enter') processar(this.value)">
<canvas id="canvas" style="display:none"></canvas>

<script>
const orb = document.getElementById('orb');
const log = document.getElementById('log');
const input = document.getElementById('texto');
const cam = document.getElementById('cam');
const botoesCam = document.getElementById('botoesCam');
const canvas = document.getElementById('canvas');
const SR = window.SpeechRecognition || window.webkitSpeechRecognition;
const ehAndroid = /Android/i.test(navigator.userAgent);
let rec = null;
let iniciado = false;
let stream = null;

// pacote: nome do app no Android | scheme: atalho do app no iPhone
const APPS = {
  whatsapp:   { pacote: 'com.whatsapp',                         scheme: 'whatsapp://' },
  instagram:  { pacote: 'com.instagram.android',                scheme: 'instagram://' },
  facebook:   { pacote: 'com.facebook.katana',                  scheme: 'fb://' },
  youtube:    { pacote: 'com.google.android.youtube',           scheme: 'vnd.youtube://' },
  spotify:    { pacote: 'com.spotify.music',                    scheme: 'spotify://' },
  gmail:      { pacote: 'com.google.android.gm',                scheme: 'googlegmail://' },
  maps:       { pacote: 'com.google.android.apps.maps',         scheme: 'comgooglemaps://' },
  telegram:   { pacote: 'org.telegram.messenger',               scheme: 'tg://' },
  twitter:    { pacote: 'com.twitter.android',                  scheme: 'twitter://' },
  netflix:    { pacote: 'com.netflix.mediaclient',              scheme: 'nflx://' },
  chrome:     { pacote: 'com.android.chrome',                   scheme: 'googlechrome://' },
  calendario: { pacote: 'com.google.android.calendar',          scheme: 'calshow://' }
};

function semAcento(t) {
  return t.toLowerCase().normalize('NFD').replace(/[\u0300-\u036f]/g, '').trim();
}

function addLog(t) {
  const p = document.createElement('p');
  p.textContent = t;
  log.appendChild(p);
  log.scrollTop = log.scrollHeight;
}

function falar(t) {
  addLog('JARVIS: ' + t);
  speechSynthesis.cancel();
  const u = new SpeechSynthesisUtterance(t);
  u.lang = 'pt-BR';
  u.rate = 1;
  u.pitch = 0.9;
  speechSynthesis.speak(u);
}

// ---------- CÂMERA ----------
async function abrirCamera() {
  if (stream) return falar('A câmera já está ligada.');
  try {
    stream = await navigator.mediaDevices.getUserMedia({
      video: { facingMode: 'environment' },
      audio: false
    });
    cam.srcObject = stream;
    cam.style.display = 'block';
    botoesCam.style.display = 'block';
    falar('Câmera ativada.');
  } catch (e) {
    falar('Não consegui acessar a câmera. Verifique a permissão do navegador e se o site está em HTTPS.');
  }
}

function fecharCamera() {
  if (!stream) return falar('A câmera já está desligada.');
  stream.getTracks().forEach(t => t.stop());
  stream = null;
  cam.srcObject = null;
  cam.style.display = 'none';
  botoesCam.style.display = 'none';
  falar('Câmera desligada.');
}

function tirarFoto() {
  if (!stream) return falar('Abra a câmera primeiro.');
  canvas.width = cam.videoWidth;
  canvas.height = cam.videoHeight;
  canvas.getContext('2d').drawImage(cam, 0, 0);
  const img = document.createElement('img');
  img.src = canvas.toDataURL('image/png');
  log.appendChild(img);
  log.scrollTop = log.scrollHeight;
  falar('Foto capturada.');
}

// ---------- ABRIR APPS INSTALADOS ----------
function abrirApp(nome) {
  const app = APPS[nome];

  if (ehAndroid) {
    // Intent nativa do Android: abre o app instalado pelo nome do pacote
    window.location.href =
      'intent://#Intent;action=android.intent.action.MAIN;' +
      'category=android.intent.category.LAUNCHER;' +
      'package=' + app.pacote + ';end';
    falar('Abrindo ' + nome + '.');
  } else {
    // iPhone: usa o atalho do app. Se a página continuar visível, o app não abriu.
    let saiu = false;
    const onHide = () => { if (document.hidden) saiu = true; };
    document.addEventListener('visibilitychange', onHide);
    window.location.href = app.scheme;
    setTimeout(() => {
      document.removeEventListener('visibilitychange', onHide);
      if (!saiu) falar(nome + ' não está instalado neste celular.');
    }, 1500);
    falar('Abrindo ' + nome + '.');
  }
}

// ---------- COMANDOS ----------
function processar(cmd) {
  if (!cmd || !cmd.trim()) return;
  input.value = '';
  addLog('Você: ' + cmd);
  const c = semAcento(cmd);

  if (/^(ola|oi|jarvis)/.test(c)) return falar('Olá. Em que posso ajudar?');

  if (c.includes('horas')) {
    const h = new Date().toLocaleTimeString('pt-BR', { hour: '2-digit', minute: '2-digit' });
    return falar('São ' + h);
  }

  if (c.includes('data') || c.includes('dia e hoje')) {
    const d = new Date().toLocaleDateString('pt-BR', { weekday: 'long', day: 'numeric', month: 'long' });
    return falar('Hoje é ' + d);
  }

  // Câmera
  if (c.includes('fechar camera') || c.includes('desligar camera')) return fecharCamera();
  if (c.includes('tirar foto') || c === 'foto') return tirarFoto();
  if (c.includes('camera')) return abrirCamera();

  // Apps instalados
  const mApp = c.match(/abrir (.+)/);
  if (mApp) {
    const alvo = mApp[1].replace(/\s/g, '');
    const nomeApp = Object.keys(APPS).find(k => alvo.includes(k));
    if (nomeApp) return abrirApp(nomeApp);
    return falar('Não conheço o aplicativo ' + mApp[1] + '. Posso adicioná-lo se você me disser o nome do pacote.');
  }

  const mPesq = c.match(/pesquis[ea] (?:por )?(.+)/);
  if (mPesq) {
    window.open('https://www.google.com/search?q=' + encodeURIComponent(mPesq[1]), '_blank');
    return falar('Pesquisando ' + mPesq[1]);
  }

  const mTimer = c.match(/(?:cronometro|timer) (?:de )?(\d+) minutos?/);
  if (mTimer) {
    const min = parseInt(mTimer[1], 10);
    setTimeout(() => falar('Tempo esgotado.'), min * 60000);
    return falar('Cronômetro de ' + min + ' minutos iniciado.');
  }

  falar('Desculpe, ainda não sei fazer isso.');
}

// ---------- VOZ ----------
if (SR) {
  rec = new SR();
  rec.lang = 'pt-BR';
  rec.continuous = false;
  rec.onresult = e => {
    orb.classList.remove('ouvindo');
    processar(e.results[0][0].transcript);
  };
  rec.onerror = rec.onend = () => orb.classList.remove('ouvindo');
}

orb.onclick = () => {
  if (!iniciado) {
    iniciado = true;
    falar('Sistemas online.');
  }
  if (!rec) return falar('Reconhecimento de voz não suportado aqui. Use o campo de texto.');
  orb.classList.add('ouvindo');
  rec.start();
};
</script>
</body>
</html>
