# portfolio

Projeto React + TypeScript criado com [Vite](https://vite.dev).

## Como rodar

```bash
npm install
npm run dev      # servidor de desenvolvimento
npm run build    # build de produção em dist/
npm run preview  # visualiza o build localmente
npm run lint     # verifica o código com oxlint
```

## Estrutura

```
public/            arquivos estáticos servidos como estão (ex.: favicon)
src/
  assets/          imagens e ícones importados pelo código
  components/      peças de interface reutilizáveis (ex.: Header)
  pages/           telas completas do site, montadas com componentes (ex.: Home)
  styles/          CSS global e estilos compartilhados
  App.tsx          componente raiz que organiza o layout
  main.tsx         ponto de entrada: monta o App no #root do index.html
```
