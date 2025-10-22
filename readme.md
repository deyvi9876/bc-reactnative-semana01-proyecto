![alt text](image.png)

Proyecto: Mi App Personal con Expo + NativeWind

Este proyecto es una aplicación creada con Expo, React Native, TypeScript y NativeWind.
Muestra una sección de perfil (ProfileSection) con una foto, nombre, rol y breve descripción, y está configurada para ejecutarse tanto en navegador (web) como en dispositivos móviles.

🚀 Tecnologías utilizadas

Expo SDK 54

React Native

TypeScript

NativeWind (TailwindCSS para React Native)

React Navigation

Expo Router

React Native Web

Babel Preset Expo

📦 Estructura del proyecto
mi-app-personal/
│
├── src/
│   ├── assets/
│   │   └── PerfilFoto.jpg
│   ├── components/
│   │   └── ProfileSection.tsx
│   ├── App.tsx
│   └── ...
│
├── package.json
├── tsconfig.json
├── tailwind.config.js
├── babel.config.js
└── README.md

⚙️ Instalación y configuración
1️⃣ Clonar el proyecto
git clone <url-del-repositorio>
cd mi-app-personal

2️⃣ Instalar dependencias
npm install


En caso de conflictos con dependencias:

npm install --legacy-peer-deps

🌈 Configuración de NativeWind

Asegúrate de tener la referencia correcta en tsconfig.json:

{
  "compilerOptions": {
    "jsx": "react-jsx",
    "strict": true
  },
  "include": [
    "src",
    "components",
    "App.tsx",
    "babel.config.js",
    "tailwind.config.js"
  ],
  "references": [
    { "path": "./node_modules/nativewind/types" }
  ]
}


Y en tu babel.config.js:

module.exports = function (api) {
  api.cache(true);
  return {
    presets: ['babel-preset-expo'],
    plugins: ['nativewind/babel'],
  };
};

🧩 Componente principal

📄 src/components/ProfileSection.tsx

import { View, Text, Image } from 'react-native';

export default function ProfileSection() {
  const name = "Deyvi Valencia";
  const role = "Desarrollador Frontend";

  ///return (
    <View style={{ marginTop: 50 }} className="items-center py-10 bg-blue-100">
      <Image
        source={require("../src/assets/PerfilFoto.jpg")}
        style={{ width: 100, height: 100, borderRadius: 50 }}
      />
      <Text className="text-2xl font-bold text-gray-800">{name}</Text>
      <Text className="text-lg text-gray-600 mb-2">{role}</Text>
      <Text className="text-center text-gray-500 px-10">
        Apasionado por el aprendizaje y la creación de soluciones digitales que transforman ideas en experiencias reales.
      </Text>
    </View>
  );
}

🖼️ Imagen de perfil

📁 Coloca la imagen del perfil en:

src/assets/PerfilFoto.jpg


Y asegúrate de que el nombre coincida exactamente (respetando mayúsculas/minúsculas).

🌐 Ejecutar el proyecto
🔹 En web
npx expo start --web

🔹 En móvil
npx expo start


Luego escanea el código QR con la app Expo Go.

🧰 Errores comunes y soluciones
Error	Causa	Solución
Module not found: Can't resolve '../assets/PerfilFoto.jpg'	La imagen no está en la ruta correcta	Verifica que esté dentro de src/assets/PerfilFoto.jpg
Could not resolve dependency @expo/webpack-config	Conflicto de versiones Expo	Usa npm install @expo/webpack-config --legacy-peer-deps
Pantalla azul en el navegador	Web no configurado	Ejecuta npx expo install react-dom react-native-web
nativewind/types no encontrado	Falta referencia de tipado	Agrega /// <reference types="nativewind/types" /> en App.tsx
🧪 Scripts útiles
Comando	Descripción
npx expo start	Inicia el proyecto (móvil o navegador)
npx expo start --web	Ejecuta directamente en el navegador
npm run android	Compila para Android
npm run ios	Compila para iOS (solo macOS)
🧾 Licencia

Este proyecto es de uso educativo y personal.
Puedes modificarlo libremente para tus prácticas o portafolio.