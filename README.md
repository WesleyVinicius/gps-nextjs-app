# Coletor Geodésico GPS — PWA (Next.js)

Aplicação web progressiva desenvolvida como atividade prática da disciplina de **SIG-Web** (Prof. José Rui). Ela obtém coordenadas geodésicas pelo receptor GNSS de dispositivos móveis e exibe a posição em um mapa, com cálculo dinâmico de *Bounding Box*.

## Sobre o Projeto

Em vez de desenvolvimento nativo, o projeto usa recursos modernos da web (**Next.js** e **PWA**) para acessar diretamente o sensor de localização do aparelho. A interface mostra os parâmetros geodésicos capturados e renderiza a posição sobre a base cartográfica do OpenStreetMap.

## Principais Recursos

- **Leitura GNSS de alta precisão:** usa a `Geolocation API` com `enableHighAccuracy: true`, priorizando dados de satélite em vez de triangulação por rede ou Wi-Fi.
- **Dados geodésicos detalhados:** exibe latitude, longitude, margem de erro horizontal em metros (com indicador de qualidade do sinal), altitude e *timestamp*.
- **Mapa interativo com Bounding Box:** mapa do OpenStreetMap (camada Mapnik) centralizado nas coordenadas capturadas, com marcador e uma área aproximada de 1 km² (Δ = 0,005°).
- **Instalável e com suporte offline (PWA):** `manifest.json` (`display: standalone`) e *Service Worker* (`sw.js`) com página de contingência (`offline.html`), permitindo uso em campo sem conexão contínua.

## Tecnologias

| Categoria | Tecnologia |
|---|---|
| Framework | Next.js (App Router) |
| Linguagem | TypeScript |
| Estilização | CSS Modules / CSS puro |
| Cartografia e sensores | Web Geolocation API e OpenStreetMap |

## Estrutura de Arquivos

```text
gps-nextjs-app/
├── app/
│   ├── globals.css        # Reset e estilos globais
│   ├── layout.tsx         # Estrutura base e registro do Service Worker
│   ├── page.tsx           # Captura GNSS, cálculo do Bounding Box e estados
│   └── page.module.css    # Estilos da interface
├── public/
│   ├── manifest.json      # Metadados para instalação como PWA
│   ├── sw.js              # Cache e fallback offline
│   ├── offline.html       # Tela exibida sem conectividade
│   └── icons/
│       └── icon.svg       # Ícone vetorial da aplicação
└── package.json
```

## Como Executar

### Requisitos

- [Node.js](https://nodejs.org/) v18 ou superior
- `npm` ou `yarn`

### Instalação

```bash
npm install
npm run dev
```

Depois, acesse `http://localhost:3000` no navegador.

## Testes em Dispositivos Móveis

A `Geolocation API` só funciona em contextos seguros (**HTTPS** ou `localhost`). Para testar a captura real em um smartphone, há duas opções:

### 1. Rede local com HTTPS

```bash
npm run dev -- --experimental-https
```

Acesse o IP da máquina mostrado no terminal (ex.: `https://192.168.1.15:3000`) pelo navegador do celular e aceite o aviso de certificado autoassinado.

### 2. Deploy na nuvem (Vercel)

Publique o repositório no GitHub e importe-o na [Vercel](https://vercel.com). Ela gera automaticamente uma URL pública com certificado SSL válido.

## Créditos

- **Desenvolvimento e adaptação:** Wesley Vinicius Fernandes
- **Referência base:** Prof. José Rui — disciplina de SIG-Web