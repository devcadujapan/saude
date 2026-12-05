# 🩺 Saúde Diária — Monitoramento Completo

🔗 **Acesse o app:** https://devcadujapan.github.io/saude/

Aplicativo web simples para **registrar e acompanhar sinais de saúde** direto no celular: pressão arterial, glicemia, temperatura, saturação de oxigênio (SpO₂) e peso. Feito em HTML, CSS e JavaScript puro, sem dependências, sem servidor e sem cadastro. Funciona como PWA: pode ser instalado na tela inicial e usado offline.

## Funcionalidades

- **Pressão arterial:** sistólica, diastólica e pulso (opcional)
- **Glicemia (mg/dL):** com o momento da medição (Jejum, Pós-refeição ou Outro)
- **Outros sinais:** temperatura (°C), SpO₂ (%) e peso (kg)
- **Observações:** sintomas, medicamentos e anotações
- **Data e hora editáveis**, com botão para usar a data e a hora atuais
- **Classificação automática** de pressão, glicemia, temperatura e SpO₂, com cores
- **Relatório:** último valor de temperatura, SpO₂ e peso, e histórico completo
- **Exportação para Excel (CSV)**
- Layout pensado para o smartphone
- Instalável e funcional offline (PWA)

Cada registro pode ter apenas uma medição (por exemplo, só o peso) ou várias ao mesmo tempo. É preciso preencher pelo menos um dos sinais para salvar.

## Como usar

1. Na tela inicial, confira a data e a hora da medição (ou toque em **Usar data e hora atuais**).
2. Preencha as medições que você fez.
3. Toque em **Salvar Registro**.
4. Toque em **Ver Relatório** para consultar o histórico ou exportar para o Excel.

## Valores de referência

As classificações usam valores de referência comuns e são apenas informativas.

### Pressão arterial (mmHg)

| Classificação        | Critério                                |
|----------------------|-----------------------------------------|
| Normal               | sistólica < 120 e diastólica < 80       |
| Elevada              | sistólica de 120 a 129 e diastólica < 80 |
| Hipertensão grau 1   | sistólica de 130 a 139 ou diastólica de 80 a 89 |
| Hipertensão grau 2   | sistólica de 140 a 179 ou diastólica de 90 a 119 |
| Crise hipertensiva   | sistólica ≥ 180 ou diastólica ≥ 120     |

### Glicemia (mg/dL)

| Classificação | Jejum      | Pós-refeição / Outro |
|---------------|------------|----------------------|
| Normal        | < 100      | < 140                |
| Pré-diabetes  | 100 a 125  | 140 a 199            |
| Diabetes      | ≥ 126      | ≥ 200                |

### Temperatura (°C)

| Classificação      | Critério        |
|--------------------|-----------------|
| Hipotermia         | abaixo de 35    |
| Abaixo do normal   | 35 a 35,9       |
| Normal             | 36 a 37,5       |
| Febre              | 37,6 a 38,9     |
| Febre alta         | 39 ou mais      |

### SpO₂ (%)

| Classificação            | Critério   |
|--------------------------|------------|
| Normal                   | ≥ 95       |
| Hipoxemia leve           | 91 a 94    |
| Hipoxemia severa         | abaixo de 91 |

> ⚠️ **Aviso:** este app é apenas um registro pessoal. As classificações são informativas e **não são diagnóstico nem substituem a avaliação de um médico**. Em caso de valores muito alterados ou de sintomas, procure atendimento médico.

## Estrutura do projeto

```
/
├── index.html      # App completo (interface, estilos e lógica)
├── manifest.json   # Configuração para instalar como app (PWA)
├── sw.js           # Service worker (uso offline)
└── README.md       # Este arquivo
```

## Como hospedar no GitHub Pages

1. Crie um repositório no GitHub (por exemplo, `saude`).
2. Envie os arquivos do projeto para a **raiz** do repositório.
3. Vá em **Settings → Pages**.
4. Em **Build and deployment**, escolha **Deploy from a branch**, selecione a branch `main` e a pasta `/ (root)`, e salve.
5. Aguarde alguns minutos. O app ficará disponível em:

```
https://devcadujapan.github.io/saude/
```

## Como instalar no celular

- **Android (Chrome):** abra o endereço do app, toque no menu ⋮ e escolha **Adicionar à tela inicial** (ou **Instalar app**).
- **iPhone (Safari):** abra o endereço do app, toque em **Compartilhar** e escolha **Adicionar à Tela de Início**.

## Onde ficam os dados

Os registros são salvos **apenas no navegador do seu aparelho** (`localStorage`). Nada é enviado para a internet.

- os dados **não são sincronizados** entre aparelhos;
- limpar os dados do navegador **apaga o histórico**;
- vale **exportar o CSV** de vez em quando como backup.

## Exportação para Excel

Na tela **Relatório**, toque em **Exportar para Excel**. O arquivo usa `;` como separador e UTF-8, e abre normalmente no Excel e no Google Planilhas.

Colunas: Data, Hora, Sistólica, Diastólica, Pulso, Classif. Pressão, Glicemia, Momento Glicemia, Classif. Glicemia, Temperatura (°C), SpO₂ (%), Peso (kg) e Observações.

## Atualizando o app

Depois de substituir os arquivos no GitHub, o celular pode continuar mostrando a versão antiga por causa do cache offline. Feche o app e abra de novo (às vezes duas vezes) para carregar a nova versão. Em mudanças grandes, altere o nome do cache no `sw.js` para forçar a atualização.

## Tecnologias

- HTML5, CSS3 e JavaScript (sem frameworks)
- localStorage para armazenamento
- Service Worker e Web App Manifest (PWA)

---

Desenvolvido por [Carlos Hisaba](https://hisaba-dev.com/).  
© 2026 Todos os direitos reservados.
