<!--
{
  "source": "https://guide.joomla.org/help-pages-references/workflows/workflow-editor",
  "title": "Editor de Fluxo de Trabalho",
  "description": "",
  "author": ""
}
-->

## Descrição

O Editor de Fluxo de Trabalho mostra um fluxo de trabalho como um diagrama. As etapas são caixas e as transições são as linhas entre elas. Você pode adicionar, editar, mover e remover etapas e transições no diagrama, em vez de nas listas separadas.

### Tutoriais

* [Fluxo de Publicação](jdocmanual?article=user/workflows/workflow).
* [Cenários de Fluxo de Trabalho](jdocmanual?article=user/workflows/workflow-scenarios).

### Páginas de Ajuda Relacionadas

* [Fluxos de Trabalho](jdocmanual?article=help/workflows/workflows).
* [Etapas](jdocmanual?article=help/workflows/stages-basic-workflow).
* [Transições](jdocmanual?article=help/workflows/transitions-basic-workflow).

## Como Acessar

- Ative os Fluxos de Trabalho em **Conteúdo → Artigos → Opções → Aba de Integração** no menu do Administrador. Em seguida...
- Selecione **Conteúdo → Fluxos de Trabalho** no menu do Administrador.
- Selecione o botão na coluna **Gráfico** do fluxo de trabalho.

## Captura de Tela

![editor de fluxo de trabalho com três etapas e três transições](../../../pt/images/workflows/workflow-editor/01-workflow-editor.png)

## O Diagrama

Acima do diagrama você vê o nome do fluxo de trabalho, se ele está ativado e o número de etapas e transições.

- **Etapa** Uma caixa com o nome da etapa e o seu estado: Autorizado ou Não autorizado. A etapa para itens novos está marcada com Predefinido.
- **Transição** Uma linha com uma seta da etapa atual para a etapa de destino. O nome da transição está na linha. Uma transição desativada tem uma linha tracejada.
- **De qualquer um** Esta caixa roxa não é uma etapa. As linhas que saem desta caixa são transições que podem ser usadas em todas as etapas.

## Adicionar uma Etapa

1. Selecione **Adicionar etapa**.
2. Preencha o formulário e selecione **Guardar e fechar**.
3. Arraste a nova etapa para o lugar certo.

## Adicionar uma Transição

Você pode fazer isso de duas maneiras:

- Aponte para uma etapa ativada. Aparecem pontos verdes na borda. Arraste de um ponto para outra etapa ativada. O formulário abre com as duas etapas já preenchidas.
- Selecione **Adicionar transição** e escolha a **Etapa atual** e a **Etapa alvo** no formulário. Escolha **Tudo** como etapa atual para uma transição a partir de qualquer etapa.

Preencha o resto do formulário e selecione **Guardar e fechar**. No formulário você também define o que a transição faz e quem pode usá-la.

## Editar ou Remover uma Etapa ou Transição

Aponte para a etapa ou para o nome da transição e selecione o botão com os três pontos. Depois escolha editar ou remover.

![menu de uma etapa com as opções Editar etapa e Remover etapa](../../../pt/images/workflows/workflow-editor/02-workflow-editor-menu.png)

- A etapa padrão não pode ser removida. Defina primeiro outra etapa como padrão.
- Uma etapa com transições não pode ser removida. Remova primeiro as suas transições.
- As etapas e transições removidas vão para a lixeira e deixam de ser mostradas no diagrama. Para restaurá-las ou excluí-las permanentemente, abra a lista de etapas ou transições, selecione **Opções de filtro** e escolha o estado **Na reciclagem**.

## Organizar o Diagrama

- **Mover uma etapa** Arraste a etapa. A nova posição é salva automaticamente após alguns segundos. Espere pela mensagem **Todas as alterações guardadas.** no canto superior direito antes de fechar o editor.
- **Mover a visualização** Arraste o fundo, ou arraste na pequena visão geral no canto inferior esquerdo.
- **Zoom** Use os botões de mais e menos no canto inferior direito. O botão abaixo deles, **Ajustar à vista**, mostra o diagrama inteiro.
- **Visão geral** Selecione o botão da visão geral para ocultá-la ou mostrá-la.

As posições só mudam a aparência do diagrama, não o funcionamento do fluxo de trabalho.

## Ver o Diagrama em um Artigo

Autores e editores também podem ver o diagrama, sem poder alterar o fluxo de trabalho. Abra um artigo na administração ou no site e selecione **Vista de gráfico** ao lado de **Etapa do fluxo de trabalho**. O diagrama mostra para onde o artigo pode ir a seguir.

## Barra de Ferramentas

- **Fechar** Volta para a lista de fluxos de trabalho.
- **Ajuda** Abre esta página de ajuda.
- **Atalhos** Mostra os atalhos de teclado.

## Atalhos de Teclado

| Tecla | Ação |
| --- | --- |
| Alt + N | Adicionar uma etapa |
| Alt + M | Adicionar uma transição |
| Tab | Ir para o grupo seguinte: botões, etapas, transições |
| Teclas de seta | Ir para o item seguinte ou anterior do grupo |
| Enter ou Espaço | Selecionar a etapa ou transição e abrir o seu menu |
| E | Editar a etapa ou transição selecionada |
| Delete ou Backspace | Remover a etapa ou transição selecionada |
| Shift + teclas de seta | Mover a etapa selecionada. Se nada estiver selecionado: mover a visualização |
| Escape | Limpar a seleção |
| `+` ou `=` | Aumentar o zoom |
| `-` ou `_` | Diminuir o zoom |
| F | Ajustar o diagrama inteiro à visualização |

## Dicas

- O que você pode fazer depende das suas permissões. Se você não puder criar itens no fluxo de trabalho, os botões **Adicionar etapa** e **Adicionar transição** não são mostrados.
- O editor está disponível a partir do Joomla 6.1.
