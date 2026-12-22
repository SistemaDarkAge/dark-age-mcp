# Dark Age na sua IA

Plugin da mesa virtual de RPG [Dark Age](https://darkagerpg.com) para Claude e Codex. Ele instala de uma vez o conector (as suas campanhas, fichas e regras) e as skills que ensinam a IA a usar o site.

> Versão de testes: este repositório aponta para o ambiente de homologação (`https://hom.darkagerpg.com/mcp`).

## Claude (site e app)

1. Abra [Personalizar](https://claude.ai/customize) e entre em **Plugins**.
2. Clique em **Add**, **Add marketplace** e **Add from a repository**, e cole `SistemaDarkAge/dark-age-mcp`.
3. Instale o **Dark Age** e entre com a sua conta quando a tela abrir.

## Claude Code

```
claude plugin install dark-age --marketplace SistemaDarkAge/dark-age-mcp
```

Dentro do Claude Code, o comando é `/plugin install dark-age --marketplace SistemaDarkAge/dark-age-mcp`. Depois, digite `/mcp`, escolha `dark-age` e entre com a sua conta.

## Codex

```
codex plugin marketplace add SistemaDarkAge/dark-age-mcp
codex plugin add dark-age@dark-age-mcp
codex mcp login dark-age
```

## Segurança

A IA só vê e altera o que você mesmo pode no site, e nada é gravado sem a sua confirmação no chat. Para desconectar, use a página Conexões de IA do Dark Age.
