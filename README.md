# Desafio Shopify – Seção de Vendedores via Metaobject

Seção customizada para tema Shopify (base: **Dawn 16.2.0**) que lista dinamicamente todos os vendedores ativos cadastrados no metaobject `store_vendor`.

## Arquivos do desafio
| Arquivo | O que é |
|---|---|
| `sections/ec-vendors-metaobject.liquid` | A seção: marcação Liquid + schema configurável |
| `assets/ec-vendors-metaobject.css` | Estilos da seção (carregados só onde ela é usada) |
| `templates/index.json` | Seção adicionada à página inicial |

O restante é o tema Dawn original, sem alterações.

## Metaobject `store_vendor`
**Conteúdo → Metaobjects → Adicionar definição.** Tipo: `store_vendor`. Opções ativadas: *Status de rascunho e ativo* e *Acesso à API de vitrines virtuais*.

| Campo | Chave | Tipo |
|---|---|---|
| Nome | `nome` | Texto de linha única |
| Cargo | `cargo` | Texto de linha única |
| Foto | `foto` | Imagem (arquivo) |
| Nivel | `nivel` | Texto de linha única, regex `^(Ouro\|Prata\|Bronze)$` |
| Produtos | `produtos` | Lista de produtos |

## Configurações no Theme Editor
- Título e subtítulo da seção
- Texto acima dos produtos e mensagem quando não há vendedores
- Itens por linha no **desktop** (1–6) e no **mobile** (1–2)
- Cor da borda, cor de fundo do card e cor de fundo da seção
- Espaçamento interno do card, espaço entre cards, espaço acima e abaixo da seção
- Máximo de produtos por card

## Decisões técnicas
- **Sem JavaScript**: tudo é renderizado em Liquid, no servidor.
- **CSS isolado**: arquivo próprio, carregado só com a seção. Os valores do schema entram como variáveis CSS com escopo em `#shopify-section-{{ section.id }}`, então várias instâncias na mesma página não conflitam.
- **Imagens otimizadas**: `image_url` + `image_tag` com `srcset`, `width`/`height` definidos (evita CLS) e `loading="lazy"`.
- **Grid responsivo**: colunas do mobile configuráveis, tablet com no máximo 2, desktop conforme o schema.
- **Não quebra sem dados**: sem foto mostra um ícone, campos vazios são omitidos e, sem registros ativos, aparece uma mensagem configurável (ou nada, se ela estiver vazia).
- **Acessibilidade**: listas semânticas, `alt` nas imagens e nível da medalha com texto para leitores de tela.

## Como rodar
```bash
npm install -g @shopify/cli
shopify theme dev -s SUA-LOJA.myshopify.com --open
```
No editor de temas (tecla `e`), a seção aparece como **EC - Vendedores**.

## Checklist (DoD)
- [x] Section criada e funcional
- [x] Metaobjects renderizados dinamicamente
- [x] Testado com mínimo 5 registros
- [x] `shopify theme check` sem ocorrências nos arquivos do desafio
- [ ] Configurações via Schema funcionando no Theme Editor
- [ ] Responsividade validada
- [ ] Não quebra sem dados / testado com 0 registros
- [ ] Lighthouse sem impacto negativo relevante
- [ ] Preview link
