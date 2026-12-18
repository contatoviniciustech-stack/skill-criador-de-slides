# Criador de Slides

Skill que cria apresentações HTML a partir de textos, roteiros ou temas. Permite entrevistar o usuário sobre a identidade da marca, definir o estilo visual e gerar slides com ou sem animações.

## Fluxo

1. **Marca** — escolha usar a identidade da sua marca ou seguir sem uma identidade definida. Com marca, a skill reutiliza um perfil existente ou conduz uma entrevista e salva `perfil-marca-<nome>.md`.
2. **Conteúdo** — envie um texto, roteiro, arquivo ou link, ou peça a geração do conteúdo a partir de um tema.
3. **Estilo** — escolha clássico, animado, motion, cinematográfico ou deixe a skill recomendar.
4. **Entrega** — receba a apresentação HTML com navegação por teclado, controles e indicador de página.

## Instalação

Copie a pasta `criador-de-slides` para o diretório de skills da sua ferramenta. A estrutura deve ficar assim.

```text
skills/
└── criador-de-slides/
    └── SKILL.md
```

O diretório de instalação depende da ferramenta utilizada. Consulte a documentação dela para localizar a pasta de skills.

## Uso

Invoque a skill pelo nome, usando o mecanismo de seleção de skills da sua ferramenta. Uma solicitação de exemplo aparece abaixo.

```text
Use a skill criador-de-slides para criar uma apresentação para minha marca sobre o lançamento do produto.
```

Também é possível enviar o conteúdo logo no pedido.

```text
Use a skill criador-de-slides para transformar este roteiro em slides animados no formato 16:9.
```

## Recursos

- Entrevista adaptativa sobre público, posicionamento, tom de voz e identidade visual.
- Uso de logos, paletas, fontes e referências fornecidas.
- Apresentações 16:9 ou 9:16, conforme a finalidade.
- Animações em CSS e JavaScript com suporte à preferência por movimento reduzido.
- Cenas 3D com Three.js quando fizerem sentido, mediante disponibilidade e autorização para obter dependências.
- HTML autocontido sempre que possível, com recursos auxiliares em caminhos relativos quando necessários.

## Arquivos

```text
criador-de-slides/
└── SKILL.md
```

O HTML gerado pode ser aberto no navegador. Quando houver recursos auxiliares, mantenha-os junto à apresentação, preservando a estrutura de pastas entregue.
