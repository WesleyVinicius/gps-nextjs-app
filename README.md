```markdown
# Coletor Geodésico GPS — PWA (Next.js)

Aplicação web progressiva desenvolvida como atividade prática da disciplina de **SIG-Web** (Prof. José Rui), voltada à obtenção de coordenadas geodésicas via receptor GNSS de dispositivos móveis e visualização em mapa com cálculo dinâmico de *Bounding Box*.

## Sobre o Projeto

Em vez de recorrer ao desenvolvimento nativo tradicional, esta implementação utiliza recursos modernos do ecossistema web (**Next.js** e **PWA**) para acessar diretamente o sensor de localização do aparelho. A interface exibe os parâmetros geodésicos obtidos e renderiza a posição exata sobre a base cartográfica do OpenStreetMap.

### Principais Recursos

* **Leitura GNSS de Alta Precisão:** Utiliza a `Geolocation API` configurada com `enableHighAccuracy: true`, priorizando dados provenientes de satélites em detrimento de triangulação por rede ou Wi-Fi.
* **Dados Geodésicos Detalhados:** Exibe latitude, longitude, margem de erro horizontal em metros (acompanhada de indicador de qualidade do sinal), altitude e *timestamp* sincronizado.
* **Mapa Interativo com Bounding Box:** Integração com OpenStreetMap (camada Mapnik) centralizado nas coordenadas capturadas, delimitando uma área aproximada de $1\text{ km}^2$ ($\Delta = 0{,}005^\circ$) com marcador pontual.
* **Suporte Offline e Instalação (PWA):** Configurado com `manifest.json` (`display: standalone`) e *Service Worker* (`sw.js`) com página de contingência (`offline.html`), permitindo o uso em atividades de campo sem conexão contínua.

---

## Tecnologias Utilizadas

* **Framework:** Next.js (App Router)
* **Linguagem:** TypeScript
* **Estilização:** CSS Modules / CSS puro
* **Cartografia & Sensores:** Web Geolocation API & OpenStreetMap

---

## Arquitetura de Arquivos

```text
gps-nextjs-app/
├── app/
│   ├── globals.css        # Reset e definições globais de estilo
│   ├── layout.tsx         # Estrutura base e registro do Service Worker
│   ├── page.tsx           # Lógica de captura GNSS, cálculo de Bounding Box e estados
│   └── page.module.css    # Estilização modularizada da interface
├── public/
│   ├── manifest.json    # Metadados para instalação como PWA
│   ├── sw.js            # Gerenciamento de cache e fallback offline
│   ├── offline.html     # Tela exibida na ausência de conectividade
│   └── icons/
│       └── icon.svg     # Ícone vetorial da aplicação
└── package.json
```

---

## Ambiente de Desenvolvimento

### Requisitos
* [Node.js](https://nodejs.org/) (v18 ou mais recente)
* Gerenciador de pacotes (`npm` ou `yarn`)

### Instalação e Execução

1. Instale as dependências do projeto:
   ```bash
   npm install
   ```

2. Inicie o servidor local:
   ```bash
   npm run dev
   ```

3. Acesse `http://localhost:3000` no navegador.

---

## Testes em Dispositivos Móveis

Por questões de segurança dos navegadores, a `Geolocation API` opera apenas em contextos seguros (**HTTPS** ou `localhost`). Para validar a captura real em um smartphone:

* **Via Rede Local (HTTPS Experimental):**
  Execute o servidor habilitando certificado local:
  ```bash
  npm run dev -- --experimental-https
  ```
  Acesse o endereço IP da máquina exibido no terminal (ex.: `[https://192.168.1.15:3000](https://192.168.1.15:3000)`) pelo navegador do celular e aceite o aviso de certificado autoassinado.

* **Via Deploy em Nuvem (Vercel):**
  Publique o repositório no GitHub e importe-o na [Vercel](https://vercel.com) para obter automaticamente uma URL pública com certificado SSL válido.

---

## Créditos e Autoria

* **Desenvolvimento / Adaptação:** Wesley Vinicius Fernandes
* **Referência Base:** Prof. José Rui — Disciplina de SIG-Web
```