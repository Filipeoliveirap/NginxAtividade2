# Configuração de Redirecionamento de Páginas para uma Aplicação ReactJs no Nginx

Documentação com os passos necessários para servir uma aplicação ReactJs pelo Nginx, corrigindo o problema de redirecionamento de rotas.

---

## 1. Gerar o build da aplicação React

Na pasta do projeto React, gerar os arquivos estáticos de produção:

```bash
npm run build
```

Isso vai gerar uma pasta `dist` (se for Vite) ou `build` (se for Create React App) com os arquivos prontos pra servir.

## 2. Copiar o build para dentro do container

Estou usando o WSL, então, no terminal do WSL (fora do container), copiar o conteúdo do build para o diretório padrão do Nginx:

Se for Vite (pasta `dist`):

```bash
docker cp dist/. nome_do_container:/var/www/html/
```

Se for Create React App (pasta `build`):

```bash
docker cp build/. nome_do_container:/var/www/html/
```

O ponto no final do caminho é pra copiar o conteúdo da pasta e não a pasta em si.

## 3. Instalar o Nginx

Dentro do container, instalar o Nginx:

```bash
apt install nginx -y
```

## 4. Editar a configuração do Nginx

Abrir o arquivo de configuração do site padrão:

```bash
nano /etc/nginx/sites-available/default
```

Apagar todo o conteúdo do arquivo e substituir por:

```nginx
server {
    listen 80;
    server_name localhost;

    root /var/www/html;
    index index.html;

    location / {
        try_files $uri $uri/ /index.html;
    }
}
```

A linha `try_files $uri $uri/ /index.html;` é o que resolve o problema de rotas. Ela diz pro Nginx: tenta achar o arquivo, se não achar, devolve o `index.html` e deixa o React Router cuidar da rota.

Salvar com `Ctrl+O`, confirmar com `Enter` e sair com `Ctrl+X`.

## 5. Iniciar o Nginx

Iniciar o Nginx:

```bash
service nginx start
```

## 6. Testar o redirecionamento

Testar a rota principal:

```bash
curl http://localhost
```

Deve retornar o HTML da aplicação React com o `<div id="root"></div>`.

Agora testar uma rota interna da aplicação (trocar pelo nome de uma rota que exista no projeto):

```bash
curl http://localhost/sua-rota
```

Se retornar o mesmo HTML, o redirecionamento está funcionando. O Nginx está devolvendo o `index.html` e o React Router vai resolver a rota no navegador.

## Resumo

| Ação | Comando |
|---|---|
| Gerar build do React | `npm run build` |
| Copiar build pro container | `docker cp dist/. container:/var/www/html/` |
| Testar configuração do Nginx | `nginx -t` |
| Iniciar o Nginx | `service nginx start` |
| Reiniciar o Nginx | `service nginx restart` |
| Recarregar configuração | `service nginx reload` |
