# Bot de Clima no Telegram com n8n

Este projeto consiste em um chatbot no Telegram desenvolvido utilizando o n8n. O bot recebe o nome de uma cidade e retorna informações climáticas em tempo real utilizando a API do OpenWeather.

------------------------------------------------------------------------

## Tecnologias Utilizadas

-   n8n
-   Docker / Docker Compose
-   Telegram Bot API
-   OpenWeather API
-   Ngrok (exposição do webhook)

------------------------------------------------------------------------

## Arquivo do Workflow

O workflow está disponível no arquivo:

    workflow-telegram-chatbot.json

Importe este arquivo no n8n para criar automaticamente o fluxo.

------------------------------------------------------------------------

## Como Importar o Workflow no n8n

1.  Acesse o painel do n8n no navegador.
2.  Clique em **Workflows** → **Import**.
3.  Selecione o arquivo `workflow-telegram-chatbot.json`.
4.  Após a importação, o workflow aparecerá no editor.

------------------------------------------------------------------------

## Configuração das Credenciais

### Telegram (Credencial criada no n8n)

O token do Telegram já deve ser configurado diretamente dentro do n8n,
utilizando o sistema de credenciais.

Passos:

1.  No Telegram, procure por **@BotFather**.

2.  Execute os comandos:

        /start
        /newbot

3.  Escolha um nome e um username para o bot.

4.  Copie o token gerado.

No n8n:

1.  Acesse **Credentials** → **New Credential**.
2.  Selecione **Telegram API**.
3.  Informe o token do bot.
4.  Salve a credencial.
5.  No node **Entrada Telegram**, selecione essa credencial criada.

Observação: o token do Telegram não precisa estar no arquivo `.env`,
pois ele é armazenado diretamente nas credenciais do n8n.

------------------------------------------------------------------------

### OpenWeather

1.  Crie uma conta em https://openweathermap.org/
2.  Gere sua API Key.

Essa chave deve ser configurada como variável de ambiente no arquivo
`.env`.

Exemplo de `.env`:

``` env
OPENWEATHER_API_KEY=SUA_API_KEY_AQUI
NGROK_AUTHTOKEN=SEU_TOKEN_NGROK
NGROK_DOMAIN=SEU_DOMINIO_NGROK
```

O Docker Compose irá carregar automaticamente essas variáveis.

------------------------------------------------------------------------

## Variáveis de Ambiente Esperadas

  -----------------------------------------------------------------------
  Variável                            Descrição
  ----------------------------------- -----------------------------------
  OPENWEATHER_API_KEY                 Chave da API do OpenWeather

  NGROK_AUTHTOKEN                     Token de autenticação do Ngrok

  NGROK_DOMAIN                        Domínio configurado no Ngrok

  TELEGRAM_BOT_TOKEN                  Utilizado apenas para criação da
                                      credencial no n8n (não obrigatório
                                      no .env)
  -----------------------------------------------------------------------

------------------------------------------------------------------------

## Como Subir o Ambiente com Docker

No diretório onde estão os arquivos `docker-compose.yml` e `.env`,
execute:

``` bash
docker compose down
docker compose up -d
```

Acesse o n8n pelo navegador:

    http://localhost:5678 ou pelo domínio configurado no Ngrok

------------------------------------------------------------------------

## Como Executar o Chatbot

1.  Certifique-se de que o container do n8n está em execução.
2.  No painel do n8n, abra o workflow importado.
3.  Clique em **Activate** para ativar o fluxo.
4.  Abra o Telegram e acesse o bot criado.
5.  Envie uma mensagem no formato:

```{=html}
<!-- -->
```
    Cidade,UF

------------------------------------------------------------------------

### Exemplo de Teste

Envie:

    Três de Maio,RS

Retorno esperado:

    ☀️ A temperatura em Três de Maio é de 24°C,  céu limpo! A sensação é de 24°C e a umidade 77%

Os valores podem variar conforme o clima real.

------------------------------------------------------------------------

## Tratamento de Erros

Caso a cidade não seja encontrada ou o formato esteja incorreto, o bot
retornará:

    ❌ Não foi possível encontrar a Cidade. Tente novamente! Use o formato Cidade,UF (ex.: São Paulo,SP).

------------------------------------------------------------------------

## Funcionamento do Workflow (Resumo)

1.  Entrada Telegram\
    Recebe a mensagem enviada pelo usuário.

2.  Formatar Cidade\
    Ajusta o texto para o formato aceito pela API.

3.  Consultar API OpenWeather\
    Realiza a consulta usando a variável de ambiente
    OPENWEATHER_API_KEY.

4.  Validar Resposta\
    Verifica se a resposta da API é válida.

5.  Montar Mensagem\
    Gera a mensagem de resposta para o usuário.

6.  Enviar Resposta ou Erro\
    Retorna a mensagem ao Telegram.

------------------------------------------------------------------------

## Teste

![Bot de clima em funcionamento](teste.jpeg)

------------------------------------------------------------------------

## Autoria

Projeto desenvolvido por Daiane Stevens.
