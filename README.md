# Registo de Treino

Aplicação web pessoal para registar treinos de ginásio. Funciona no telemóvel, instala-se como uma app e trabalha sem internet.

## Funcionalidades

- **Dia**: marcar cada dia como treino ou descanso e registar os exercícios, com séries, reps e peso por série, além de notas.
- **Semana** (de segunda a domingo): mostra se aumentaste os pesos em relação à semana anterior, exercício a exercício. Ao domingo, o resumo aparece também no próprio dia.
- **Calendário**: vista mensal, estatísticas e histórico por data.
- **Progresso**: gráfico do peso máximo, volume ou reps de cada exercício, com o teu recorde.
- Temporizador de descanso, lista de exercícios comuns e opção "Desfazer".

## Instalar no telemóvel

Abre o site no telemóvel e:

- **iPhone (Safari)**: Partilhar → *Adicionar ao ecrã principal*
- **Android (Chrome)**: menu ⋮ → *Instalar aplicação* / *Adicionar ao ecrã principal*

## Os teus dados

Os dados ficam guardados **apenas no telemóvel** (localStorage do browser) e nada é enviado para nenhum servidor.
Para não os perderes, usa de vez em quando **Calendário → Cópia de segurança → Descarregar cópia**. Para os recuperar noutro telemóvel, usa *Restaurar de ficheiro*.

## Estrutura

| Ficheiro | Função |
|---|---|
| `index.html` | A aplicação completa (HTML, CSS e JavaScript, sem dependências) |
| `sw.js` | Service worker que guarda a app em cache para funcionar offline |
| `manifest.webmanifest` | Nome, ícones e cores para instalar como app |
| `icons/` | Ícones da aplicação |

## Atualizar a aplicação

Depois de alterares o `index.html`, muda a constante `VERSION` em `sw.js` (por exemplo, para `treino-v2`) para que os telemóveis recebam a nova versão.
