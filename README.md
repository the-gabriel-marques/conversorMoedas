# Conversor de Moedas 💱🌍

Aplicativo mobile construído com React Native e Expo para realizar a conversão manual de valores entre diferentes moedas (Real, Dólar, Euro e Libra) sem a necessidade de integração com APIs externas. O projeto utiliza taxas de câmbio fixas no código, focando na lógica de conversão matemática, manipulação de múltiplos estados e estilização de uma interface limpa e moderna.

## 🚀 Funcionalidades

* **Entrada validada:** Campo de texto focado em valores numéricos, com bloqueio para conversões zeradas, vazias ou com a mesma moeda de origem e destino.
* **Seleção interativa de moedas:** Menus *dropdown* com exibição dinâmica da bandeira correspondente à moeda selecionada (BRL, USD, EUR, GBP).
* **Troca Rápida (Swap):** Botão dedicado para inverter instantaneamente a moeda de origem e a de destino.
* **Cálculo e Formatação Automática:** Lógica matemática centralizada em uma "moeda base" e formatação visual nativa do resultado usando o padrão monetário correto (R$, $, €, £).
* **Histórico de Conversões:** Lista dinâmica rolável que salva e exibe em tempo real o histórico das últimas conversões realizadas pelo usuário durante a sessão.
* **Interface Moderna:** Design organizado com o uso de cartões (*cards*), sombras (*elevation*), cantos arredondados e paleta de cores focada em usabilidade e clareza.

## 🛠️ Tecnologias Utilizadas

* **React Native (Expo CLI):** Framework e plataforma principal.
* **JavaScript:** Lógica de negócio e cálculos matemáticos.
* **Expo Router:** Estruturação do aplicativo baseada em rotas de arquivo (pasta `app/`).
* **React Hooks:** Utilização intensa do `useState` para controle do valor digitado, moedas selecionadas, resultado e array de histórico.
* **@react-native-picker/picker:** Biblioteca da comunidade para renderização nativa dos menus de seleção.
* **Intl.NumberFormat:** API nativa do JavaScript para formatação precisa de valores monetários.
* **Componentes Nativos:** Uso de `View`, `Text`, `TextInput`, `TouchableOpacity`, `Image`, `SafeAreaView` e `FlatList`.
* **StyleSheet:** Criação de estilos encapsulados e responsivos direto no componente.