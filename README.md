# Capacitor + Hot-Reload no Dispositivo

Pronto! Instalei o Capacitor e criei a configuração com hot-reload.  
Para rodar no dispositivo, siga estes passos:

---

## 1️⃣ Exportar e preparar
Exporte para seu GitHub, depois:
```bash
git pull
npm install
```

---

## 2️⃣ Inicializar plataformas
```bash
npx cap add ios
npx cap add android
```

---

## 3️⃣ Build e sync
```bash
npm run build
npx cap sync
```

---

## 4️⃣ Executar no device/emulador
```bash
npx cap run ios      # no macOS com Xcode
npx cap run android  # Android Studio instalado
```

---

💡 **Dica:** após `git pull`, sempre rode:
```bash
npx cap sync
```
antes de rodar novamente.
