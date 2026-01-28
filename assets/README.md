# Pasta Assets

Esta pasta é destinada para armazenar imagens e outros recursos estáticos do projeto.

## Imagens Utilizadas

As imagens utilizadas na landing page são carregadas diretamente do Unsplash através de URLs. Se você quiser baixar e usar imagens locais, você pode:

1. Baixar as imagens dos links fornecidos no rodapé do site
2. Salvar nesta pasta `assets/`
3. Atualizar os caminhos no arquivo `index.html` de URLs para caminhos locais (ex: `assets/hero.jpg`)

## Links das Imagens

### Hero (Imagem Principal)
- **URL**: https://images.unsplash.com/photo-1507525428034-b723cf961d3e?w=1600&q=80
- **Descrição**: Praia tropical brasileira
- **Fonte**: Unsplash

### Fernando de Noronha
- **URL**: https://images.unsplash.com/photo-1544551763-46a013bb70d5?w=800&q=80
- **Descrição**: Praia paradisíaca com águas cristalinas
- **Fonte**: Unsplash

### Gramado
- **URL**: https://images.unsplash.com/photo-1515542622106-78bda8ba0e5b?w=800&q=80
- **Descrição**: Paisagem serrana com arquitetura europeia
- **Fonte**: Unsplash

### Lençóis Maranhenses
- **URL**: https://images.unsplash.com/photo-1559827260-dc66d52bef19?w=800&q=80
- **Descrição**: Dunas e lagoas cristalinas
- **Fonte**: Unsplash

## Como Usar Imagens Locais

Se preferir usar imagens locais:

1. Baixe as imagens e salve nesta pasta com nomes descritivos:
   - `hero.jpg`
   - `fernando-noronha.jpg`
   - `gramado.jpg`
   - `lencois-maranhenses.jpg`

2. No arquivo `index.html`, substitua as URLs por:
   ```html
   <img src="assets/hero.jpg" alt="...">
   ```

3. No arquivo `styles.css`, na seção `#hero`, substitua a URL por:
   ```css
   background-image: url('assets/hero.jpg');
   ```
