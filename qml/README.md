# Arquitetura de Camadas QML

Estrutura organizada em camadas para a interface do usuário.

## Estrutura de Camadas

```
ui/
├── Main.qml                 # Ponto de entrada da UI
├── qmldir                   # Módulo principal
│
├── pages/                   # 📄 Páginas completas
│   ├── ExamplePage.qml
│   └── qmldir
│
├── views/                   # 👁️ Views complexas
│   └── (seções reutilizáveis de páginas)
│
├── components/              # 🧩 Componentes reutilizáveis
│   ├── CustomButton.qml
│   ├── CustomInput.qml
│   └── qmldir
│
├── dialogs/                 # 💬 Modais e diálogos
│   └── (popups, confirmações, etc)
│
├── styles/                  # 🎨 Sistema de design
│   ├── Colors.qml          (Singleton)
│   ├── Fonts.qml           (Singleton)
│   ├── Spacing.qml         (Singleton)
│   └── qmldir
│
├── utils/                   # 🛠️ Utilitários JS
│   └── (helpers, formatters, validators)
│
└── assets/                  # 🖼️ Recursos estáticos
    └── (images, icons, fonts)
```

---

## Responsabilidades de Cada Camada

### **pages/**
- Páginas completas da aplicação
- Composição de views e components
- Navegação entre telas
- **Exemplo**: LoginPage, HomePage, OrderPage

```qml
// pages/LoginPage.qml
import "../components"
import "../styles"

Page {
    CustomInput { /* ... */ }
    CustomButton { /* ... */ }
}
```

###  **views/**
- Seções complexas reutilizáveis
- Agrupamento de componentes relacionados
- Lógica de apresentação específica
- **Exemplo**: ProductList, CartSummary, CategorySidebar

```qml
// views/ProductList.qml
import "../components"

ListView {
    delegate: ProductCard { /* ... */ }
}
```

###  **components/**
- Componentes atômicos reutilizáveis
- Sem lógica de negócio
- Focados em UI e interação
- **Exemplo**: Button, Input, Card, Badge

```qml
// components/CustomButton.qml
import "../styles"

Button {
    background: Rectangle {
        color: Colors.primary
    }
}
```

###  **dialogs/**
- Modais e popups
- Confirmações e alertas
- Formulários em overlay
- **Exemplo**: ConfirmDialog, AlertDialog, FormModal

```qml
// dialogs/ConfirmDialog.qml
import QtQuick.Controls

Dialog {
    title: "Confirmar"
    standardButtons: Dialog.Yes | Dialog.No
}
```

###  **styles/**
- Sistema de design centralizado
- Cores, fontes, espaçamentos
- **Todos são Singletons**
- Garantem consistência visual

```qml
// styles/Colors.qml
pragma Singleton
import QtQuick

QtObject {
    readonly property color primary: "#d97d54"
}
```

**Uso:**
```qml
import "../styles"

Rectangle {
    color: Colors.primary
}

Text {
    font.pixelSize: Fonts.large
}
```

### **utils/**
- Funções JavaScript utilitárias
- Validações, formatações, helpers
- Lógica pura sem UI

```js
// utils/Validators.js
.pragma library

function validateEmail(email) {
    return /^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(email)
}
```

**Uso:**
```qml
import "../utils/Validators.js" as Validators

Text {
    text: Validators.validateEmail(input.text) ? "✓" : "✗"
}
```

### **assets/**
- Imagens, ícones, fontes
- Recursos estáticos
- Organizados por tipo

```
assets/
├── images/
│   ├── logo.png
│   └── background.jpg
├── icons/
│   └── menu.svg
└── fonts/
    └── custom-font.ttf
```

---

## Boas Práticas

### Faça

```qml
// ✅ Importe estilos
import "../styles"

// ✅ Use estilos centralizados
color: Colors.primary
font.pixelSize: Fonts.large
spacing: Spacing.medium

// ✅ Componentes pequenos e focados
// CustomButton.qml - faz apenas uma coisa

// ✅ Use qmldir para organizar módulos
module chopp_ui.components
CustomButton 1.0 CustomButton.qml
```

### Evite

```qml
// Cores hardcoded
color: "#d97d54"  // Use Colors.primary

// Valores mágicos
font.pixelSize: 16  // Use Fonts.normal

// Componentes gigantes
// Um arquivo com 500+ linhas

// Lógica de negócio em QML
// Deixe isso para os Controllers C++
```

---

## Fluxo de Comunicação

```
Main.qml
    ↓
pages/LoginPage.qml
    ↓
components/CustomInput.qml
    ↓
styles/Colors.qml (Singleton)
```

```
C++ Controller (chopp_ui)
    ↓
pages/OrderPage.qml
    ↓
views/ProductList.qml
    ↓
components/ProductCard.qml
```

---

## Criando Módulos

Cada subpasta pode ter seu `qmldir` para criar um módulo:

```qml
// components/qmldir
module chopp_ui.components
CustomButton 1.0 CustomButton.qml
CustomInput 1.0 CustomInput.qml
```

**Uso:**
```qml
import chopp_ui.components

CustomButton { /* ... */ }
```

---

## Exemplo Completo

### 1. Criar Estilo
```qml
// styles/Colors.qml
pragma Singleton
import QtQuick
QtObject {
    readonly property color primary: "#d97d54"
}
```

### 2. Criar Componente
```qml
// components/CustomButton.qml
import "../styles"
Button {
    background: Rectangle { color: Colors.primary }
}
```

### 3. Criar View
```qml
// views/ProductList.qml
import "../components"
ListView {
    delegate: CustomButton { /* ... */ }
}
```

### 4. Criar Página
```qml
// pages/OrderPage.qml
import "../views"
import "../components"
Page {
    ProductList { /* ... */ }
}
```

### 5. Usar no Main
```qml
// Main.qml
import "pages"
OrderPage { /* ... */ }
```

---

## Recursos

- **Singletons**: Use `pragma Singleton` para estilos
- **qmldir**: Organize módulos em cada pasta
- **Imports relativos**: `"../styles"` para navegar
- **Assets**: Use `qrc:/` ou caminhos relativos