# Urban Lunch: Testes de Aplicativo Móvel

Projeto de testes do **Urban Lunch**, aplicativo Android para pedir comida de restaurantes da cidade e retirar o pedido em pontos de coleta, desenvolvido durante o bootcamp de QA da TripleTen.

## Objetivo

Elaborar um checklist de testes a partir dos requisitos do aplicativo, executá-lo em um emulador Android e registrar os defeitos encontrados.

## Escopo

Fluxo completo de pedido, em 6 áreas:

1. Seleção do local de coleta (mapa e lista de restaurantes)
2. Escolha dos pratos
3. Confirmação do pedido
4. Tela de acompanhamento do pedido (coleta)
5. Pedido entregue
6. Notificações de erro

## Resultados

| Verificações | Aprovadas | Reprovadas | Bugs registrados |
|---|---|---|---|
| 37 | 30 | 7 | 7 |

### Exemplos de verificações reprovadas

- O mapa não mostra a ordem dos pontos de coleta
- O nome do restaurante sobrepõe o preço do prato
- O valor total não corresponde ao esperado (preço dos pratos mais a entrega)
- Informações de prazo e tempo restante de preparo do pedido não são exibidas conforme os requisitos
- O botão "Recebi o Pedido" não é exibido conforme os requisitos

## Ferramentas

- **Android Studio** (emulador Android, Pixel 5)
- **Jira** (registro de defeitos)
- **Google Sheets** (checklist e resultados)
- Análise de requisitos e layouts (Figma)

## Conteúdo do Repositório

- `Urban_Lunch_Checklist_e_Resultados.xlsx`: checklist com o status de cada verificação

## O que aprendi

- Criar checklists de teste mobile a partir de requisitos e layouts
- Configurar emulador Android e instalar um aplicativo (APK) para testes
- Testar mapas, listas, fluxos de pedido, rolagem de tela e mensagens de erro (inclusive permissão de geolocalização)
- Registrar defeitos de forma clara e reproduzível

## Melhorias Possíveis

- Ampliar o checklist com testes em diferentes tamanhos de tela e versões do Android
- Incluir testes de interrupção (ligação, perda de conexão, mudança de orientação)
- Testar em dispositivos reais, além do emulador
- Automatizar parte dos testes
