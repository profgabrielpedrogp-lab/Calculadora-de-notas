# Calculadora de presença

Calculadora de percentual de presença de estudantes, com a identidade do Educandário Angelo Gomes.

Responsável: **Professora Jaqueline Gomes**

## Como funciona

Informe o total de aulas e o número de faltas. A calculadora mostra:

- Percentual de presença: (total de aulas − faltas) ÷ total de aulas × 100
- Aulas presentes
- Percentual de faltas
- Situação em relação ao mínimo de 75% (LDB)

Não há envio de dados: tudo roda no navegador.

## Estrutura

```
index.html        página da calculadora (arquivo único, com CSS e JS)
assets/logo.png   logo da escola
```

## Publicar com GitHub Pages

1. Crie um repositório no GitHub, por exemplo `calculadora-presenca`.
2. Envie todos os arquivos desta pasta para a raiz do repositório.
3. Vá em **Settings → Pages**.
4. Em **Build and deployment**, escolha **Deploy from a branch**, branch `main` e pasta `/ (root)`.
5. Aguarde alguns minutos. O endereço será `https://SEU-USUARIO.github.io/calculadora-presenca/`.

## Personalizar

- Para mudar o mínimo de presença, altere `const LIMITE = 75;` no `index.html`.
- Para trocar a logo, substitua `assets/logo.png` mantendo o mesmo nome.
