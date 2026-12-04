# Gestão de Estoque – Field Service (demonstração)

Versão de demonstração do app de estoque de TI usado no SharePoint.

- Abra o `index.html` no navegador ou publique pelo **GitHub Pages** (Settings → Pages → Branch `main` / pasta `root`).
- Os dados ficam **só no navegador** de quem abre (IndexedDB). Nada é enviado para nenhum servidor.
- Na primeira abertura o app cria **dados de exemplo**. O botão **↻ Recriar dados de exemplo**, no menu, volta ao cenário inicial.
- O seletor **Simular perfil** (ADM global, ADM, Usuário) e o **Simular técnico logado** permitem testar as permissões.
- Gráficos (Chart.js) e Excel (SheetJS) são carregados de CDN, então precisam de internet.

A versão oficial roda dentro do SharePoint, com o banco compartilhado na lista do site. Esta cópia não acessa esses dados.
