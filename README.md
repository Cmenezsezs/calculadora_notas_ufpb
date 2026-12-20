# Calculadora de Notas — UFPB

Aplicação web estática, responsiva e sem dependências de servidor desenvolvida para que estudantes da **Universidade Federal da Paraíba (UFPB)** analisem sua situação acadêmica em tempo real, conforme os critérios oficiais da **Resolução CONSEPE/UFPB nº 29/2020**.

**Acesse a ferramenta online:** [calculadoradenotasufpb.netlify.app](https://calculadoradenotasufpb.netlify.app)

## Preview 

<img width="1022" height="594" alt="Captura de tela 2026-12-20 113655" src="https://github.com/user-attachments/assets/67e613ce-b262-4d00-8f35-2f25612b08e9" />


## Funcionalidades

* **Média Simples e Ponderada:** adicione até 10 avaliações ou atividades com pesos iguais ou personalizados.
* **Cálculo em Tempo Real:** atualização imediata da média parcial, maior nota, menor nota e indicador visual na escala de 0 a 10.
* **Simulador de Exame Final:** controle deslizante e campo numérico para testar notas na prova final e verificar a média final resultante.
* **Verificador de Frequência (75%):** calcula o percentual de presença e informa quantas horas-aula de falta ainda restam dentro do limite permitido.
* **Validação Inteligente:** aceita separador decimal com vírgula ou ponto (`7,5` ou `7.5`) e exibe alertas inline para valores inválidos.
* **Exportação Rápida:** botão para copiar um resumo formatado do resultado para a área de transferência.

## Critérios Acadêmicos (Resolução CONSEPE/UFPB nº 29/2020)

| Faixa de Média Parcial (MP) | Situação | Observação |
| :--- | :--- | :--- |
| $\text{MP} \ge 9{,}0$ | **Aprovado com excelência** | Dispensado do exame final |
| $7{,}0 \le \text{MP} < 9{,}0$ | **Aprovado por média** | Dispensado do exame final |
| $4{,}0 \le \text{MP} < 7{,}0$ | **Exame Final (EF)** | Requer Média Final $\ge 5{,}0$ |
| $\text{MP} < 4{,}0$ | **Reprovado direto** | Sem direito ao exame final |

> **Frequência mínima obrigatória:** a aprovação em componentes curriculares presenciais da UFPB exige no mínimo **75%** de presença.

### Fórmulas Utilizadas

A **Média Final (MF)** após a realização do exame final atribui peso **6** à média parcial e peso **4** à nota do exame final:

$$
\text{MF} = \frac{\text{MP} \times 6 + \text{EF} \times 4}{10}
$$

Para alcançar aprovação após o exame final ($\text{MF} \ge 5{,}0$), a nota mínima necessária ($\text{EF}_{\min}$) é dada por:

$$
\text{EF}_{\min} = \frac{50 - 6 \times \text{MP}}{4}
$$

## Tecnologias Utilizadas

* **HTML5** semântico e acessível
* **Tailwind CSS (v3.4)** via CDN para estilização responsiva
* **JavaScript (ES6+)** puro (Vanilla JS), executado 100% no navegador
* **Netlify** para hospedagem estática com HTTPS automático

## Como Executar Localmente

Por ser uma aplicação puramente front-end, não é necessária nenhuma etapa de build ou instalação de pacotes:

1. Clone este repositório:

   ```bash
   git clone https://github.com/Cmenezsezs/calculadora-ufpb.git
   ```
2. Acesse a pasta do projeto e abra o arquivo `index.html` diretamente no navegador.

## Estrutura do Projeto

* `index.html` — código-fonte completo da aplicação (marcação, estilos e lógica de cálculo).
* `README.md` — documentação do projeto.

## Autor

Desenvolvido por **[@Cmenezsezs](https://github.com/Cmenezsezs)**.
