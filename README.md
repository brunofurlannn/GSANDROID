# Solar Shield - Android Kotlin Developer

Projeto desenvolvido para a **Global Solution 2026.1 - Space Connect** da FIAP.

## Integrantes

- Marcos Paulo Frison - RM 552774
- Murilo Fernandes - RM 553582
- Bruno Furlan - RM 553604
- Turma: 3SIZ

## Descrição da solução

O **Solar Shield** é um aplicativo Android desenvolvido em **Kotlin** com **Jetpack Compose** para monitoramento de eventos de clima espacial. A aplicação consome dados reais da API **NASA DONKI - GST**, exibe eventos de tempestade geomagnética, classifica o risco pelo índice **Kp** e permite favoritar eventos para consulta posterior.

## Tema da Global Solution

O projeto está alinhado ao tema **Space Connect**, conectando tecnologia espacial, dados orbitais e impacto real na Terra. A solução apoia operadores de infraestrutura crítica na identificação de riscos de clima espacial que podem afetar telecomunicações, energia, satélites e sistemas de navegação.

## API utilizada

- NASA DONKI - Geomagnetic Storms GST
- Base URL: `https://api.nasa.gov/`
- Endpoint: `DONKI/GST`
- Chave utilizada: `DEMO_KEY`

## Funcionalidades

- Splash Screen com transição automática.
- Onboarding com ícone, título, descrição e botões de avançar/voltar.
- Persistência do onboarding com SharedPreferences.
- Navigation Compose.
- Quatro telas principais: Home, Eventos, Favoritos e Sobre.
- Tela de detalhes do evento.
- Consumo de WebService com Retrofit.
- Estados inicial, carregamento, sucesso e erro.
- Busca/filtro por ID ou classificação de risco.
- Favoritar e remover favoritos.
- Persistência local de favoritos com SharedPreferences.
- Clean Architecture em camadas.
- Interface com cards, chips de risco, botões, ícones, TopAppBar, Scaffold e LazyColumn.

## Arquitetura

```text
app/src/main/java/br/com/fiap/solarshield
├── data
│   ├── model
│   ├── remote
│   └── repository
├── domain
│   ├── model
│   ├── repository
│   └── usecase
├── presentation
│   ├── components
│   ├── navigation
│   ├── screens
│   └── viewmodel
├── ui/theme
└── util
```

## Fluxo de telas

1. Splash
2. Onboarding
3. Home
4. Eventos
5. Detalhes do evento
6. Favoritos
7. Sobre

## Regra de classificação de risco

- Kp menor ou igual a 4: `low`
- Kp entre 5 e 7: `moderate`
- Kp maior ou igual a 8: `severe`
- Eventos `severe` ativam `emergencyNotification = true`


## Prints das telas

### 1. Splash Screen

![Splash Screen](docs/prints/01_splash.png)


### 3. Tela inicial

![Home](docs/prints/03_home.png)

### 4. Tela de carregamento dos eventos

![Eventos Loading](docs/prints/04_eventos_loading.png)

### 5. Listagem de eventos

![Eventos](docs/prints/05_eventos.png)

### 6. Detalhes do evento

![Detalhes](docs/prints/06_detalhes.png)

### 7. Favoritos

![Favoritos](docs/prints/07_favoritos.png)

### 8. Sobre o projeto

![Sobre](docs/prints/08_sobre.png)

