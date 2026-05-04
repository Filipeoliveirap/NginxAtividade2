# Configuração do Apache Bench e Teste de Carga em uma Aplicação ReactJs

Documentação com os passos para instalar o Apache Bench e executar um teste de carga na home de uma aplicação ReactJs servida pelo Nginx.

---

## O que é o Apache Bench

O Apache Bench (ab) é uma ferramenta de linha de comando para fazer testes de carga em servidores web. Apesar do nome, ele não tem relação com usar o Apache como servidor — ele testa qualquer servidor HTTP, incluindo o Nginx.

Ele dispara um número definido de requisições HTTP para uma URL e no final mostra um relatório com métricas como: requisições por segundo, tempo médio de resposta, requisições que falharam, tempo da mais lenta, entre outras.

---

## 1. Instalar o Apache Bench

```bash
apt update
apt install apache2-utils -y
```

## 2. Descobrir o IP da máquina alvo

Na máquina onde o Nginx está rodando com a aplicação React, pegar o IP:

```bash
hostname -I
```

## 3. Executar o teste de carga

Na máquina onde o Apache Bench foi instalado, rodar:

```bash
ab -n 1000 -c 100 http://IP_DA_MAQUINA_ALVO/
```

Onde:

- `-n 1000` — número total de requisições que serão enviadas
- `-c 100` — número de requisições simultâneas (concorrentes)
- A barra `/` no final da URL é obrigatória

## 4. Interpretar o resultado

O Apache Bench retorna um relatório com as seguintes informações principais:

- **Server Software** — servidor que está respondendo (ex: nginx/1.24.0)
- **Complete requests** — total de requisições completadas
- **Failed requests** — quantas requisições falharam (o ideal é 0)
- **Requests per second** — quantas requisições por segundo o servidor aguentou
- **Time per request (mean)** — tempo médio que cada requisição levou
- **Transfer rate** — taxa de transferência dos dados

Na parte de **Connection Times** ele mostra os tempos mínimo, médio, mediana e máximo de cada etapa da conexão (connect, processing, waiting).

No final, a tabela de **Percentage of the requests served within a certain time** mostra a distribuição dos tempos. Por exemplo, se 95% das requisições foram atendidas em 7ms, significa que o servidor manteve um desempenho estável.

## 5. Exemplo de resultado

```
Concurrency Level:      100
Time taken for tests:   0.057 seconds
Complete requests:      1000
Failed requests:        0
Requests per second:    17550.33 [#/sec] (mean)
Time per request:       5.698 [ms] (mean)

Percentage of the requests served within a certain time (ms)
  50%      5
  66%      6
  75%      6
  80%      7
  90%      7
  95%      7
  98%      8
  99%      8
 100%      8 (longest request)
```

Nesse exemplo: 1000 requisições, 0 falhas, 17.550 requisições por segundo, e 100% das requisições atendidas em no máximo 8ms.

## 6. Outros exemplos de uso

Teste com mais requisições e maior concorrência:

```bash
ab -n 5000 -c 200 http://IP_DA_MAQUINA_ALVO/
```

Testar uma rota específica da aplicação:

```bash
ab -n 1000 -c 100 http://IP_DA_MAQUINA_ALVO/sua-rota
```

## Resumo

| Ação | Comando |
|---|---|
| Instalar o Apache Bench | `apt install apache2-utils -y` |
| Teste de carga básico | `ab -n 1000 -c 100 http://IP/` |
| Teste com mais carga | `ab -n 5000 -c 200 http://IP/` |
| Testar rota específica | `ab -n 1000 -c 100 http://IP/rota` |
