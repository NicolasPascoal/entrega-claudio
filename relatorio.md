# Relatório — Laboratório de Inspeção HTTP/HTTPS — Fluxo A (Administrador)

> **Como usar este template.** Preencha cada campo `[...]` com sua resposta e arraste as capturas de tela diretamente para os locais indicados. Preserve a formatação Markdown.
>
> **Escopo:** este fluxo inclui HTTP em texto claro, HTTPS sem decriptação e HTTPS com decriptação TLS pelo Fiddler Classic.

---

## Como anexar capturas de tela

1. Faça a captura de tela e salve como PNG.
2. No editor do GitHub ou GitHub.dev, posicione o cursor no local indicado.
3. Arraste o PNG para o editor. O GitHub inserirá uma linha `![image](...)`.

---

## Identificação

| Campo | Valor |
|---|---|
| Nome | Nicolas Pascoal |
| RA | 242357 |
| Nome | Lucas Péri |
| RA | 243123 |
| Disciplina | Redes de Computadores |
| Turma | b |
| Data | 11/05/2026 |
| Fluxo | **A — Aluno com privilégio de administrador** |
| SO utilizado | Windows 10  |
| Ferramenta de proxy | Fiddler Classic |
| Navegador(es) | Edge |
| Decriptação HTTPS habilitada? | sim |
| Certificado Fiddler instalado durante a atividade? | sim |

---

## Atividade 1 — Primeira captura

### Captura

![imagem](img/Capturar.PNG)

**Request-line:**

```http
GET http://example.com/favicon.ico HTTP/1.1
```

**Status-line:**

```http
HTTP/1.1 404 Not Found
```

**Cabeçalhos do request:**

| Cabeçalho | Função |
|---|---|
| `date:` | Mon, 11 May 2026 23:11:40 GMT |
| `Content-Type:`  | text/html |
| `connection:` | keep-alive |

**Resposta:**

| Campo | Valor observado |
|---|---|
| `Content-Type` | text/html |
| `Content-Length` | 528 |

---

## Atividade 2 — Anatomia de um GET

### Captura

![imagem](img/Capturar2.PNG)

**Request-line completa:**

```http
GET https://httpbingo.org/get?aluno=Nicolas&curso=redes HTTP/1.1
```

**Cabeçalhos-chave:**

| Cabeçalho | Valor |
|---|---|
| `Host` | httpbingo.org |
| `User-Agent` | Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/148.0.0.0 Safari/537.36 Edg/148.0.0.0 |
| `Accept` | text/html,application/xhtml+xml,application/xml;q=0.9,image/avif,image/webp,image/apng,*/*;q=0.8,application/signed-exchange;v=b3;q=0.7 |

**Campos do JSON de resposta:**

```json
{
  "args":{
    "aluno": [
      "Nicolas"
    ],
    "curso": [
      "redes"
    ]
  },

  "headers":{
    "Accept": [
      "text/html,application/xhtml+xml,application/xml;q=0.9,image/avif,image/webp,image/apng,*/*;q=0.8,application/signed-exchange;v=b3;q=0.7"
    ],
    "Accept-Encoding": [
      "gzip, deflate, br, zstd"
    ],
    "Accept-Language": [
      "pt-BR,pt;q=0.9,en;q=0.8,en-GB;q=0.7,en-US;q=0.6"
    ],
    "Connection": [
      "keep-alive"
    ],
    "Host": [
      "httpbingo.org"
    ]
  },

  "origin":"187.92.211.170",
}
```

**Resposta curta:** o que o campo `origin` representa? O `User-Agent` retornado coincide com o enviado?

O Origin representa o IP de origem. E sim, coincide com o enviado.

---

## Atividade 3 — POST e envio de formulário

### Captura

![imagem](img/Capturar3.PNG)

**Request-line do POST:**

```http
POST https://httpbingo.org/post HTTP/1.1
```

| Cabeçalho | Valor |
|---|---|
| `Content-Type` | application/x-www-form-urlencoded |
| `Content-Length` | 163 |

**Corpo do request:**

```text
custname=oi&custtel=13991489993&custemail=oi%40mail.com&size=large&topping=bacon&topping=cheese&delivery=20%3A45&comments=entregador+venha+rapido+pf+to+com+fome
```

**Campo `form` da resposta:**

```json
  "method": "POST",
  "origin": "187.92.211.170",
  "url": "https://httpbingo.org/post",
  "data": "custname=oi&custtel=13991489993&custemail=oi%40mail.com&size=large&topping=bacon&topping=cheese&delivery=20%3A45&comments=entregador+venha+rapido+pf+to+com+fome",
  "files": {},
  "form": {
    "comments": [
      "entregador venha rapido pf to com fome"
    ],
    "custemail": [
      "oi@mail.com"
    ],
    "custname": [
      "oi"
    ],
    "custtel": [
      "13991489993"
    ],
    "delivery": [
      "20:45"
    ],
    "size": [
      "large"
    ],
    "topping": [
      "bacon",
      "cheese"
    ]
  },
```

**Resposta curta:** qual formato codifica o corpo? Qual aba mostra literalmente os bytes enviados: `WebForms` ou `Raw`?

O corpo da requisição está codificado no formato application/x-www-form-urlencoded. E é a aba Raw,

---

## Atividade 4 — Status codes

### Captura

![img](img/Capturar4.PNG)
![img](img/Capturar5.PNG)
![img](img/Capturar6.PNG)
![img](img/Capturar7.PNG)



| # | Método | URL | Status-line | Tamanho/body |
|---|---|---|---|---|
| 1 | GET | `https://httpbingo.org/status/200` | GET https://httpbingo.org/get HTTP/1.1 | 0 |
| 2 | GET | `https://httpbingo.org/redirect-to?status_code=301&url=/get` | GET https://httpbingo.org/redirect-to?status_code=301&url=/get HTTP/1.1 | 0 |
| 3 | GET | `https://httpbingo.org/status/404` | GET https://httpbingo.org/status/404 HTTP/1.1 | 0 |
| 4 | GET | `https://httpbingo.org/status/500` | GET https://httpbingo.org/status/500 HTTP/1.1 | 0 |

**Resposta curta:** no `301`, qual cabeçalho informa o destino do redirecionamento?


O cabeçalho que informa o destino é o: location.

---

## Atividade 5 — Cabeçalhos essenciais

### Captura

![img](img/Capturar14.PNG)

| Cabeçalho | Req/Resp | Valor capturado | Função |
|---|---|---|---|
| `Host` | Req | httpbingo.org| dominio do servidor|
| `User-Agent` | Req | Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML like Gecko) Chrome/148.0.0.0 Safari/537.36 Edg/148.0.0.0 | Indetifica o software cliente |
| `Accept` | Req | text/html,application/xhtml+xml,application/xml;q=0.9,image/avif,image/webp,image/apng,*/*;q=0.8,application/signed-exchange;v=b3;q=0.7 | Informa os tipos de midia |
| `Content-Type` | Resp | content-type: application/json; charset=utf-8 | Especifica o tipo do conteudo |
| `Content-Length` | Resp | 155 | Lê o tamanho do conteudo |
| `Content-Encoding` | Resp | zstd | Econdifica o conteudo |
| `Set-Cookie` | Req | teste=1 | envia de volta ao servidor o valor armazenado pelo cliente |
| `Cache-Control` | Resp | max-age=3600 | controla o cache |
| `Strict-Transport-Security` | Resp | max-age=31536000 | Força o cliente a se comunicar com o servidor por conexão HTTPs |

**Resposta curta:** qual é o papel de `Content-Encoding` e de `Strict-Transport-Security`?

Content-Encoding indica como o conteúdo da resposta foi comprimido/codificado antes de ser enviado ao cliente.
Strict-Transport-Security (HSTS) informa ao navegador que o site deve ser acessado somente via HTTPS por um período de tempo.

---

## Atividade 6 — HTTP vs HTTPS

### Captura — HTTP puro

![img](img/Capturar8.PNG)

### Captura — HTTPS sem decriptação

![img](img/Capturar9.PNG)

### Captura — HTTPS com decriptação

![img](img/Capturar10.PNG)

| Situação | O que ficou visível? | O que ficou oculto? |
|---|---|---|
| HTTP puro | tudo | nada |
| HTTPS sem decriptação | nada | tudo |
| HTTPS com decriptação | tudo | nada |

**Resposta curta:** por que a decriptação HTTPS pelo Fiddler exige instalar um certificado raiz?

A decriptação HTTPS pelo Fiddler exige um certificado raiz porque ele atua como intermediário (“man-in-the-middle”) entre navegador e servidor. O navegador só aceita a conexão HTTPS se confiar no certificado gerado pelo Fiddler, por isso é necessário instalar o certificado raiz dele como autoridade confiável.

---

## Atividade 7 — Cookies e sessão

### Captura

captura 1
![img](img/Capturar11.PNG)

captura 2
![img](img/Capturar12.PNG)


| # | URL | `Set-Cookie` recebido | `Cookie` enviado |
|---|---|---|---|
| 1 | `/cookies/set?...` | disciplina=redes; professor=claudio | disciplina=redes; professor=claudio |
| 2 | `/cookies` | disciplina=redes; professor=claudio | disciplina=redes; professor=claudio |
| 3 | `/cookies` após recarregar | disciplina=redes; professor=claudio | disciplina=redes; professor=claudio |

**Resposta curta:** `Set-Cookie` apareceu em toda requisição ou apenas quando o servidor definiu/atualizou cookies? Quais atributos foram observados?

Apareceu em todas as requisições. Os atributos observados foram que os cookies se mantiveram os mesmos.

---

