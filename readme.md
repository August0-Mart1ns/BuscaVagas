 BuscaVagas

## 1. Sobre o projeto

O BuscaVagas é uma automação que realiza buscas periódicas por oportunidades de emprego remoto na área de Tecnologia da Informação (TI).

O objetivo é facilitar a procura por vagas, filtrando oportunidades relevantes e enviando um resumo por e-mail, sem a necessidade de realizar pesquisas manualmente todos os dias.

## 2. Tecnologias utilizadas

- **n8n:** criação e execução do fluxo de automação.
- **Docker:** execução dos serviços em contêineres.
- **PostgreSQL:** armazenamento e controle das oportunidades encontradas.
- **API Remotive:** obtenção de oportunidades de trabalho remoto.
- **Gmail:** envio das notificações por e-mail.
- **JavaScript:** filtragem, organização e transformação dos dados.

## 3. Como funciona

O fluxo de automação segue as seguintes etapas:

1. O Schedule Trigger inicia a execução diariamente, às 8h.
2. O HTTP Request consulta a API Remotive.
3. O código JavaScript filtra oportunidades relacionadas à área de TI.
4. O PostgreSQL armazena as oportunidades e evita duplicidades.
5. O sistema identifica as vagas que ainda não foram enviadas.
6. O JavaScript organiza as informações em uma mensagem.
7. O Gmail envia um resumo das oportunidades encontradas.
8. O PostgreSQL atualiza o status das vagas enviadas.

## 4. Tratamento de erros

O projeto possui configurações de resiliência na consulta à API:

- Até 3 tentativas em caso de falha.
- Intervalo de 2 segundos entre as tentativas.
- Tempo limite de resposta de 10 segundos.

## 5. Requisitos

- Docker Desktop instalado.
- Docker Compose.
- Conta Gmail com credencial OAuth2 configurada no n8n.
- Conexão com a internet.

## 6. Como executar

1. Baixe ou clone este repositório.
2. Configure as variáveis de ambiente utilizando o arquivo `.env.example`.
3. Inicie os serviços com:

```bash
docker compose up -d
```

4. Acesse o n8n pelo endereço:

```text
http://localhost:5678
```

5. Importe o workflow exportado e configure as credenciais necessárias.
6. Execute o fluxo ou ative o agendamento.

## 7. Segurança

As informações sensíveis, como senhas e chaves de criptografia, são armazenadas em variáveis de ambiente ou no gerenciador de credenciais do n8n.

Nenhuma senha ou token deve ser publicado no repositório.

## 8. Melhorias futuras

- Ampliar as fontes de oportunidades de emprego.
- Implementar classificação por nível de experiência.
- Melhorar os filtros por área de atuação.
- Integrar alertas de vagas recebidos por outras plataformas.

## 9. Autor

Projeto acadêmico desenvolvido no curso de Análise e Desenvolvimento de Sistemas.