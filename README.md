# EmDia

Desenvolvi este projeto juntamente com colegas de turma para a disciplina de **Webmobile** do curso de **Análise e Desenvolvimento de Sistemas (ADS)** na **Faculdade Princesa do Oeste (FPO)**, sob orientação do Prof. Esp. Wellington Menezes.

O **EmDia** é um aplicativo mobile de autocuidado desenvolvido em **React Native com Expo** para acompanhar o consumo diário de água e os horários de medicamentos. A proposta do app é ser simples, direto e funcionar **100% offline** no dispositivo.

> **Observação:** Todos os dados iniciais são fictícios. O aplicativo não recomenda medicamentos, doses ou metas diárias — ele apenas registra as informações cadastradas pela própria pessoa.

## Minha participação no projeto

Neste trabalho em equipe, atuei diretamente no desenvolvimento de partes centrais da arquitetura e da interface do aplicativo, incluindo:

- **Gerenciamento de estado e persistência (`EmDiaContext`):** implementação do contexto global com Context API, armazenamento local via `AsyncStorage` e lógica de virada do dia (reset diário da hidratação e do status dos medicamentos).
- **Navegação com Expo Router:** configuração do layout raiz com providers e modal de cadastro (`_layout.tsx`), além da barra de navegação por abas customizada (`(tabs)/_layout.tsx`).
- **Interface de hidratação (`WaterCard`):** criação do componente de resumo e barra de progresso do consumo diário de água.
- **Documentação:** elaboração e organização do `README.md` do projeto.

## O que foi implementado pela equipe

- **Tela Início:** exibe saudação com a data atual, o cartão de progresso de hidratação do dia (`WaterCard`) e o próximo remédio pendente por ordem de horário, permitindo marcar como tomado diretamente na tela.
- **Tela Água:** mostra o total ingerido em relação à meta diária, três atalhos rápidos (`+200 ml`, `+300 ml` e `+500 ml`) e o histórico do dia listado do mais recente para o mais antigo (com opção de deslizar o item para apagar um registro feito por engano).
- **Tela Remédios e Cadastro:** lista os medicamentos ordenados por horário, destaca os já tomados (pressionando e segurando o cartão é possível alternar o status) e abre um modal para cadastrar novos remédios com validação de horário (`HH:mm`).
- **Persistência e virada do dia:** os dados ficam salvos localmente com `AsyncStorage`. Quando a data do sistema muda, o app zera os registros de água do dia anterior e retorna os medicamentos cadastrados para o status pendente.

## Tecnologias e versões

- **Expo SDK:** `58` (`expo ~58.1.2`)
- **React Native:** `0.88.2` (React `19.3.0`)
- **Linguagem:** TypeScript (`~6.0.3`)
- **Navegação:** `expo-router` (abas inferiores customizadas e modal de cadastro)
- **Ícones:** `lucide-react-native` + `react-native-svg`
- **Área segura:** `react-native-safe-area-context`
- **Armazenamento local:** `@react-native-async-storage/async-storage`

## Estrutura de pastas

```text
src/
├── app/
│   ├── (tabs)/
│   │   ├── _layout.tsx      # Barra inferior com as 3 abas (Início, Água e Remédios)
│   │   ├── index.tsx        # Tela Início
│   │   ├── water.tsx        # Tela Água
│   │   └── medicines.tsx    # Tela Remédios
│   ├── _layout.tsx          # Providers (SafeArea, Context) e Stack principal
│   └── add-medicine.tsx     # Modal de cadastro de remédio
├── components/
│   ├── MedicineItem.tsx     # Cartão de remédio (Pendente / Tomado)
│   ├── PrimaryButton.tsx    # Botão reutilizável com ícone e variação de cor
│   ├── WaterCard.tsx        # Cartão de resumo e barra de progresso da água
│   └── WaterLogItem.tsx     # Linha do histórico de consumo de água
├── context/
│   └── EmDiaContext.tsx     # Estado global, persistência e reinício diário
└── theme/
    └── theme.ts             # Cores, espaçamentos, bordas e tipografia
```

## Como executar o projeto

### Pré-requisitos
- **Node.js** instalado na máquina.
- Aplicativo **Expo Go** instalado no celular (Android ou iOS) compatível com o **Expo SDK 58**, ou um emulador Android / simulador iOS configurado.

### Passo a passo

1. Clone este repositório e acesse a pasta do projeto:
```bash
git clone https://github.com/omarcosnogueira/EmDia.git
cd EmDia
```

2. Instale as dependências:
```bash
npm install
```

3. Inicie o servidor de desenvolvimento do Expo:
```bash
npx expo start
```

4. Com o terminal rodando:
   - **No celular físico:** abra o **Expo Go** (na mesma rede Wi-Fi do computador) e escaneie o QR Code exibido no terminal. Caso a rede bloqueie a conexão local, rode `npx expo start --tunnel`.
   - **No emulador:** pressione `a` no terminal para abrir no Android ou `i` para abrir no simulador iOS.

## Equipe do projeto

Projeto acadêmico desenvolvido em conjunto por:

- **Marcos Nogueira**
- **Dayslla Oliveira** *(Líder do grupo)*
- **Matheus Pinho**
- **Samuel Lopes**
- **Wesley Sousa**
