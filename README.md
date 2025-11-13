Memora
Resumo de Produto e Escopo Técnico

Resumo do Produto
Memora é um aplicativo inovador que transforma a maneira como as famílias revivem suas memórias. Utilizando inteligência artificial de ponta e reconhecimento facial, Memora organiza automaticamente seu acervo de fotos e vídeos, criando uma linha do tempo viva e interativa da sua história familiar. Diga adeus à desorganização e olá às lembranças encontradas com facilidade e compartilhadas com segurança.

Funcionalidades Principais
Cadastro e Reconhecimento Facial
Permite que os usuários cadastrem fotos dos membros da família para que a IA aprenda a reconhecê-los automaticamente.

Upload e Análise com IA
Ao enviar fotos e vídeos, a IA identifica quem está presente, o contexto, objetos e até mesmo a emoção predominante.

Classificação Inteligente
As mídias são organizadas por data, pessoas, emoções (alegria, surpresa) e eventos (aniversário, natal, viagem).

Linha do Tempo Interativa
Uma visualização cronológica e fluida da infância e dos momentos marcantes da família, fácil de navegar.

Busca por Linguagem Natural
Pesquise de forma intuitiva, como “fotos da Maria no parque em 2023” ou “vídeos do primeiro aniversário do Ravi”.

Compartilhamento Seguro
Crie álbuns e compartilhe memórias com familiares através de links privados e seguros, com controle de acesso.

Funcionalidades Secundárias
Criação de Álbuns Automáticos
A IA sugere e cria álbuns inteligentes, como 'Melhores Momentos de 2023' ou 'Férias na Praia'.

Detecção de Duplicatas
O sistema identifica fotos e vídeos duplicados ou muito similares para ajudar a manter a galeria organizada.

Lembretes de Aniversário
Receba notificações em datas especiais com uma colagem de fotos da pessoa aniversariante.

Importação de Serviços de Nuvem
Facilita a importação de fotos existentes de serviços como Google Photos e iCloud para centralizar as memórias.

APIs e Serviços Necessários
Autenticação (Firebase Authentication + JWT)
Gerencia o login seguro com provedores (Google, Email) e a emissão de tokens JWT para autorização nas APIs dos microsserviços.

Análise de Imagem (Google Cloud Vision)
API utilizada para detecção de objetos, rótulos, lugares e análise de sentimento/emoção a partir das fotos enviadas.

Reconhecimento Facial (CompreFace - Self-hosted)
Serviço de reconhecimento facial de código aberto, hospedado em uma infraestrutura privada (Docker) para garantir a privacidade dos dados faciais.

Armazenamento de Mídia (Amazon S3 ou Google Cloud Storage)
Serviços de armazenamento de objetos altamente escaláveis e seguros para guardar os arquivos originais de fotos e vídeos.

Mensageria (RabbitMQ / Kafka)
Sistema de filas para comunicação assíncrona entre os microsserviços, garantindo que o processamento de IA não bloqueie o upload do usuário.

Stack Tecnológica Recomendada
Frontend
React (Vite)
TypeScript
Tailwind CSS
Backend (Microsserviços)
Spring Boot (Java)
Node.js (opcional)
Docker
Inteligência Artificial
Google Cloud Vision API
CompreFace
Banco de Dados
PostgreSQL
Armazenamento
Amazon S3 / Firebase Storage
Infraestrutura & DevOps
RabbitMQ
API Gateway
GitHub Actions
Kubernetes (Opcional)
Estrutura de Banco de Dados Relacional (PostgreSQL)
Este modelo de dados para PostgreSQL foi projetado para ser robusto e escalável. Ele separa claramente as entidades, utiliza vetores para reconhecimento facial e normaliza as tags para permitir buscas complexas e eficientes.

usuario
id

SERIAL PRIMARY KEY

ID único do usuário.
nome

VARCHAR(255)

Nome completo do usuário.
email

VARCHAR(255) UNIQUE NOT NULL

Email de login, deve ser único.
senha_hash

VARCHAR(255) NOT NULL

Hash da senha do usuário.
created_at

TIMESTAMPTZ DEFAULT NOW()

Data de criação da conta.
pessoa
id

SERIAL PRIMARY KEY

ID único da pessoa cadastrada.
usuario_id

INTEGER REFERENCES usuario(id)

Chave estrangeira para a tabela 'usuario'.
nome

VARCHAR(255) NOT NULL

Nome da pessoa (ex: 'Papai', 'Ravi').
tipo_relacao

VARCHAR(100)

Relação com o usuário (ex: 'Pai', 'Filho(a)').
embedding_vector

vector(512)

Vetor de embedding facial (requer extensão pg_vector).
foto
id

SERIAL PRIMARY KEY

ID único da foto.
usuario_id

INTEGER REFERENCES usuario(id)

Chave estrangeira para o dono da foto.
storage_url

VARCHAR(1024) NOT NULL

URL do arquivo na nuvem (S3, GCS).
data_captura

TIMESTAMPTZ

Data e hora em que a foto foi tirada (EXIF).
local

TEXT

Descrição textual da localização (ex: 'Praia').
emocao_principal

VARCHAR(100)

Emoção predominante detectada na foto.
created_at

TIMESTAMPTZ DEFAULT NOW()

Data de upload da foto.
foto_pessoa
foto_id

INTEGER REFERENCES foto(id)

Chave estrangeira para a tabela 'foto'.
pessoa_id

INTEGER REFERENCES pessoa(id)

Chave estrangeira para a tabela 'pessoa'.
confianca

FLOAT

Nível de confiança do reconhecimento facial (0 a 1).
PRIMARY KEY

(foto_id, pessoa_id)

Chave primária composta para a relação.
foto_tag
id

SERIAL PRIMARY KEY

ID único da tag.
foto_id

INTEGER REFERENCES foto(id)

Chave estrangeira para a tabela 'foto'.
tipo

VARCHAR(100) NOT NULL

Tipo da tag (ex: 'contexto', 'objeto', 'ocr').
valor

TEXT NOT NULL

O valor da tag (ex: 'aniversário', 'cachorro').
UNIQUE

(foto_id, tipo, valor)

Garante que a mesma tag não seja duplicada.
Arquitetura de Microsserviços
Uma abordagem de microsserviços é recomendada para garantir escalabilidade, resiliência e manutenibilidade. Cada serviço tem uma responsabilidade única e se comunica com os outros de forma assíncrona.

Gateway de API
Ponto de entrada único para todas as requisições do frontend. Roteia o tráfego para o microsserviço apropriado, lida com autenticação e rate limiting.

Serviço de Autenticação e Usuários
Responsável pelo cadastro, login, gerenciamento de perfis de usuário e emissão de tokens JWT.

Serviço de Upload de Mídia
Orquestra o processo de upload: recebe o arquivo, armazena no S3/GCS e publica um evento em uma fila de mensagens para iniciar a análise.

Serviço de Processamento de IA
Consome eventos da fila de mensagens. Comunica-se com as APIs de IA (Google Vision, CompreFace) para extrair metadados e os salva no banco de dados.

Serviço de Consulta (Timeline/Busca)
Fornece endpoints otimizados para leitura, permitindo que o frontend busque e exiba a timeline, álbuns e resultados de busca de forma eficiente.

Fluxo de Dados: Upload de Foto
1
O usuário faz o upload de uma foto através do aplicativo (Frontend).

2
A requisição chega ao Gateway de API, que a roteia para o Serviço de Upload.

3
O Serviço de Upload salva o arquivo bruto no Amazon S3 e obtém uma URL/chave de acesso.

4
Em seguida, publica uma mensagem (ex: `media.uploaded`) em uma fila no RabbitMQ, contendo o ID do usuário e a chave do arquivo.

5
O Serviço de Processamento de IA, que está ouvindo a fila, consome a mensagem.

6
Este serviço faz duas chamadas paralelas: uma para o Google Vision API (para obter tags, contexto) e outra para o serviço CompreFace (para identificar rostos).

7
Com os resultados em mãos, o serviço de IA armazena todos os metadados extraídos no banco de dados PostgreSQL, associando-os à mídia correta.

8
Quando o usuário acessa sua timeline, o Frontend faz uma requisição ao Serviço de Consulta, que lê os dados já processados do PostgreSQL e os retorna de forma organizada.

Módulo de Reconhecimento e Análise de IA (Exemplo de Código)
Abaixo, um exemplo conceitual em JavaScript (Node.js) de como o serviço de processamento de IA integraria o CompreFace para reconhecimento facial e o Gemini para extrair metadados ricos de cada foto.

import { GoogleGenAI } from "@google/genai";
import fetch from 'node-fetch'; // Em um ambiente Node.js

// --- Configuração e Inicialização ---
const COMPREFACE_URL = process.env.COMPREFACE_URL; // Ex: 'http://localhost:8000'
const COMPREFACE_API_KEY = process.env.COMPREFACE_API_KEY;

const ai = new GoogleGenAI({ apiKey: process.env.API_KEY });

/**
 * Cadastra o rosto de um familiar no CompreFace.
 * @param {string} imageBase64 - Foto de referência em base64.
 * @param {string} personName - Nome da pessoa (ex: "Ravi").
 */
async function registerFace(imageBase64, personName) {
  const url = `${COMPREFACE_URL}/api/v1/recognition/faces`;
  const response = await fetch(url, {
    method: 'POST',
    headers: { 'Content-Type': 'application/json', 'x-api-key': COMPREFACE_API_KEY },
    body: JSON.stringify({ subject: personName, file: imageBase64 }),
  });
  const data = await response.json();
  console.log('Rosto cadastrado:', data);
  return data;
}

/**
 * Processa uma nova foto, identificando rostos e analisando o conteúdo.
 * @param {string} newPhotoBase64 - Nova foto para ser processada.
 * @param {string} mimeType - O tipo MIME da imagem (ex: 'image/jpeg').
 */
async function processNewPhoto(newPhotoBase64, mimeType) {
  try {
    // Passo 1: Reconhecer rostos com CompreFace
    const recogUrl = `${COMPREFACE_URL}/api/v1/recognition/recognize`;
    const faceResponse = await fetch(recogUrl, {
      method: 'POST',
      headers: { 'Content-Type': 'application/json', 'x-api-key': COMPREFACE_API_KEY },
      body: JSON.stringify({ file: newPhotoBase64, det_prob_threshold: 0.8 }),
    });
    const recognizedData = await faceResponse.json();
    const identifiedPeople = recognizedData.result
        .map(res => res.subjects[0]?.subject || 'Desconhecido')
        .filter(name => name !== 'Desconhecido');

    // Passo 2: Análise de contexto, emoção e OCR com Gemini
    const imagePart = { inlineData: { data: newPhotoBase64, mimeType } };
    const textPart = { text: 'Analise esta imagem. Descreva o contexto, a emoção principal e transcreva qualquer texto visível. Responda em JSON com chaves: "contexto", "emocao", "textoOCR".' };
    
    const geminiResponse = await ai.models.generateContent({
        model: 'gemini-2.5-flash',
        contents: { parts: [imagePart, textPart] },
    });

    let analysisResult = {};
    try {
      analysisResult = JSON.parse(geminiResponse.text);
    } catch {
      // Se o JSON falhar, armazena a resposta de texto bruto.
      analysisResult = { contexto: geminiResponse.text, emocao: 'N/A', textoOCR: 'N/A' };
    }

    // Passo 3: Consolidar e salvar os metadados
    const finalMetadata = {
      people: identifiedPeople,
      context: analysisResult.contexto || 'N/A',
      emotion: analysisResult.emocao || 'N/A',
      ocrText: analysisResult.textoOCR || 'N/A',
      processedAt: new Date().toISOString(),
    };

    console.log('Metadados Finais:', finalMetadata);
    // Próximo passo: Salvar 'finalMetadata' no campo JSONB da tabela 'media_items'.
    // Ex: await database.save('media_items', { id: photoId, metadata: finalMetadata });

    return finalMetadata;
  } catch (error) {
    console.error("Erro ao processar a imagem:", error);
    throw error;
  }
}
Guia de Integração Técnica: IA Híbrida (CompreFace + Gemini)
Este guia detalha o fluxo de trabalho para processar uma nova foto, combinando o reconhecimento facial privado do CompreFace com a análise de contexto avançada do Gemini, e como persistir esses dados de forma estruturada no PostgreSQL.

Passo 1: Cadastro de Rosto no CompreFace
Para que o sistema reconheça um familiar, primeiro precisamos treiná-lo. O frontend envia uma foto de referência e o nome da pessoa para o nosso backend, que repassa a informação para a API do CompreFace.

// BACKEND: POST /api/v1/person/register
// O frontend envia { personName: "Ravi", imageBase64: "..." }

async function registerFaceInCompreFace(personName, imageBase64) {
  const response = await fetch(`${COMPREFACE_URL}/api/v1/recognition/faces`, {
    method: 'POST',
    headers: { 'x-api-key': COMPREFACE_API_KEY, 'Content-Type': 'application/json' },
    body: JSON.stringify({
      subject: personName,
      file: imageBase64 // CompreFace aceita base64 diretamente
    }),
  });
  const data = await response.json();
  // data = { image_id: "...", subject: "Ravi" }

  // Aqui, o backend também salvaria a pessoa na tabela 'pessoa' do PostgreSQL.
  // INSERT INTO pessoa (usuario_id, nome, tipo_relacao) VALUES (...);

  return data;
}
Passo 2: Reconhecimento e Análise (Orquestração)
Quando uma nova foto é enviada, o serviço de IA executa duas tarefas em paralelo: envia a foto para o CompreFace para identificar rostos e para o Gemini para análise de conteúdo.

// SERVIÇO DE IA (Worker)
import { GoogleGenAI, Type } from "@google/genai";

const ai = new GoogleGenAI({ apiKey: process.env.API_KEY });

async function analyzePhoto(imageBase64, mimeType) {
  // Tarefa 1: Reconhecer rostos
  const recognizeFaces = fetch(`${COMPREFACE_URL}/api/v1/recognition/recognize`, {
      method: 'POST',
      headers: { 'x-api-key': COMPREFACE_API_KEY, 'Content-Type': 'application/json' },
      body: JSON.stringify({ file: imageBase64, prediction_count: 1 })
  }).then(res => res.json());

  // Tarefa 2: Analisar conteúdo com Gemini
  const analyzeContent = ai.models.generateContent({
      model: 'gemini-2.5-flash',
      contents: { 
        parts: [
          { inlineData: { data: imageBase64, mimeType } },
          { text: 'Analise esta foto e retorne um JSON com: uma lista de "tags" (objetos e contexto), a "emocao" principal, e qualquer "textoOCR" visível.' }
        ]
      },
      config: {
        responseMimeType: 'application/json',
        responseSchema: {
          type: Type.OBJECT,
          properties: {
            tags: { type: Type.ARRAY, items: { type: Type.STRING } },
            emocao: { type: Type.STRING },
            textoOCR: { type: Type.STRING },
          }
        }
      }
  });

  // Aguarda as duas promessas resolverem
  const [compreFaceResult, geminiResponse] = await Promise.all([recognizeFaces, analyzeContent]);

  // Combina os resultados
  const recognizedPeople = compreFaceResult.result[0]?.subjects.map(s => ({
    name: s.subject,
    confidence: s.similarity
  })) || [];

  const contentAnalysis = JSON.parse(geminiResponse.text);

  return { recognizedPeople, ...contentAnalysis };
}
Passo 3: Armazenamento no PostgreSQL
Com os dados combinados, o serviço de IA realiza transações no banco de dados para persistir as informações de forma relacional. Isso envolve inserir na tabela principal `foto` e depois popular as tabelas de junção `foto_pessoa` and `foto_tag`.

-- SQL (executado dentro de uma transação)
-- Supondo que a foto foi inserida e retornou o ID '123'
-- E que a pessoa 'Ravi' tem o ID '1' no nosso banco

-- 1. Inserir a foto principal (após upload para S3)
INSERT INTO foto (usuario_id, storage_url, data_captura, emocao_principal)
VALUES (1, 's3://bucket/foto.jpg', '2024-08-15 10:30:00', 'Alegria')
RETURNING id; -- digamos que retorne 123

-- 2. Associar as pessoas reconhecidas
-- (Resultado de 'recognizedPeople')
INSERT INTO foto_pessoa (foto_id, pessoa_id, confianca)
VALUES (123, 1, 0.98); -- Associando 'Ravi' com 98% de confiança

-- 3. Inserir as tags de contexto
-- (Resultado de 'contentAnalysis.tags')
INSERT INTO foto_tag (foto_id, tipo, valor) VALUES
(123, 'contexto', 'parque'),
(123, 'objeto', 'bola'),
(123, 'contexto', 'dia ensolarado'),
(123, 'ocr', 'Feliz Aniversário');
Passo 4: Exemplo de Busca Combinada
A estrutura de dados normalizada permite consultas poderosas. Para buscar "fotos do Ravi no parque", o backend construiria uma query SQL que une as tabelas para filtrar pelos critérios desejados.

-- SQL para "fotos do Ravi no parque"
-- Supondo que o ID da pessoa 'Ravi' seja 1

SELECT
  f.id,
  f.storage_url,
  f.data_captura
FROM
  foto AS f
JOIN
  foto_pessoa AS fp ON f.id = fp.foto_id
JOIN
  pessoa AS p ON fp.pessoa_id = p.id
JOIN
  foto_tag AS ft ON f.id = ft.foto_id
WHERE
  p.nome = 'Ravi' -- Critério 1: Pessoa
  AND ft.valor = 'parque' -- Critério 2: Contexto/Tag
GROUP BY
  f.id;
Módulo de Timeline e Busca Inteligente
Esta seção detalha a lógica por trás da visualização da timeline cronológica e do poderoso sistema de busca por linguagem natural, que transforma frases do dia a dia em consultas precisas ao banco de dados.

Lógica de NLP com Gemini para Busca
O backend utiliza Gemini para interpretar a busca do usuário e transformá-la em filtros estruturados. A IA extrai entidades-chave, que são então usadas para construir uma query SQL dinâmica e precisa no banco de dados PostgreSQL, aproveitando os índices do campo JSONB para performance.

// Backend - Exemplo em Node.js/Express
import { GoogleGenAI, Type } from "@google/genai";

const ai = new GoogleGenAI({ apiKey: process.env.API_KEY });

// Função que converte a busca do usuário em filtros JSON
async function parseSearchQuery(query) {
  const prompt = `
    Extraia as seguintes entidades da frase de busca:
    - pessoas (nomes próprios ou pronomes familiares como 'papai', 'mamãe')
    - contexto (lugares, eventos, objetos ou ações como 'parque', 'aniversário', 'sorrindo')
    - emocoes (sentimentos explícitos como 'feliz', 'surpreso')
    - periodo (datas ou períodos de tempo como 'ano passado', 'Natal de 2023')
    Frase: "${query}"
  `;

  const response = await ai.models.generateContent({
    model: 'gemini-2.5-flash',
    contents: prompt,
    config: {
      responseMimeType: 'application/json',
      responseSchema: {
        type: Type.OBJECT,
        properties: {
          pessoas: { type: Type.ARRAY, items: { type: Type.STRING }, description: 'Nomes de pessoas ou familiares.' },
          contexto: { type: Type.ARRAY, items: { type: Type.STRING }, description: 'Contextos, lugares ou ações.' },
          emocoes: { type: Type.ARRAY, items: { type: Type.STRING }, description: 'Emoções identificadas.' },
          periodo: { type: Type.STRING, description: 'Descrição textual do período de tempo.' },
        },
      },
    },
  });

  const filters = JSON.parse(response.text);
  console.log('Filtros extraídos:', filters);
  // Ex: para "fotos do Ravi sorrindo com a mamãe no parque em 2023"
  // filters = {
  //   "pessoas": ["Ravi", "mamãe"],
  //   "contexto": ["parque", "sorrindo"],
  //   "emocoes": [],
  //   "periodo": "2023"
  // }
  
  // O backend usaria esses filtros para montar a query SQL no PostgreSQL.
  return filters;
}
Endpoints REST
Dois endpoints principais servem o frontend: um para construir a visualização da timeline de forma eficiente e outro para processar as buscas por linguagem natural.

/**
 * GET /timeline
 * Retorna mídias agrupadas por ano e mês, e opcionalmente por evento.
 * A lógica no backend usaria queries com DATE_TRUNC no PostgreSQL.
 *
 * Resposta Agrupada:
 * {
 *   "2024": {
 *     "Julho": {
 *       "event": "Festa Junina",
 *       "media": [...]
 *     },
 *     "Agosto": {
 *       "event": "Passeio no Parque",
 *       "media": [...]
 *     }
 *   }, ...
 * }
 */
app.get('/timeline', (req, res) => { /* ... lógica de busca e agrupamento no DB ... */ });

/**
 * GET /search
 * Realiza uma busca por linguagem natural.
 * Query Params:
 *   - q (string, obrigatório): A frase da busca (ex: "davi na praia ano passado").
 *
 * Resposta:
 * {
 *   "results": [
 *     { "id": "...", "storage_key": "...", "taken_at": "...", "metadata": {...} },
 *     ...
 *   ]
 * }
 */
app.get('/search', async (req, res) => {
  const query = req.query.q;
  const filters = await parseSearchQuery(query);
  // Lógica para construir e executar a query SQL com base nos filtros
  // Ex: SELECT * FROM media_items WHERE metadata->'context' @> '"praia"' ...
  const results = await db.query(buildSearchSQL(filters));
  res.json({ results });
});
Módulo de Autenticação e Upload
Esta seção detalha o fluxo de segurança para acesso do usuário e o processo robusto de upload de mídia, que desacopla o envio do processamento de IA para uma experiência de usuário ágil e escalável.

Fluxo de Autenticação (Login com Google e JWT)
A autenticação é centralizada e baseada em JWT. Após o login, o cliente recebe um token que deve ser enviado no cabeçalho de autorização de todas as requisições para rotas protegidas.

/**
 * Endpoints do Serviço de Autenticação
 */

// POST /auth/register
// Cria um novo usuário com e-mail e senha.
// Body: { "nome": "...", "email": "...", "senha": "..." }
// Retorna: { "message": "Usuário criado com sucesso." }

// POST /auth/login
// Autentica o usuário com e-mail e senha.
// Body: { "email": "...", "senha": "..." }
// Retorna: { "accessToken": "ey...", "refreshToken": "ey..." }

// POST /auth/google
// Autentica ou cria um usuário usando um token do Google Sign-In.
// Body: { "googleToken": "..." }
// Retorna: { "accessToken": "ey...", "refreshToken": "ey..." }

// POST /auth/refresh
// Usa um refresh token para gerar um novo access token.
// Body: { "refreshToken": "..." }
// Retorna: { "accessToken": "ey..." }

/**
 * Middleware de verificação de JWT (Exemplo Conceitual)
 * Todas as rotas protegidas (ex: /upload, /timeline) devem usar este middleware.
 */
function verifyToken(req, res, next) {
  const authHeader = req.headers['authorization'];
  const token = authHeader && authHeader.split(' ')[1]; // Bearer TOKEN

  if (token == null) return res.sendStatus(401); // Unauthorized

  jwt.verify(token, process.env.JWT_SECRET, (err, user) => {
    if (err) return res.sendStatus(403); // Forbidden
    req.user = user; // Adiciona os dados do usuário (ex: id) na requisição
    next();
  });
}
Fluxo de Upload e Processamento Assíncrono com Filas
Para garantir uma experiência de usuário fluida, o upload é desacoplado do processamento de IA. O backend recebe a foto, armazena-a rapidamente e enfileira a tarefa de análise, respondendo imediatamente ao usuário.

// Backend - Exemplo em Node.js/Express com RabbitMQ
import express from 'express';
import multer from 'multer'; // Middleware para 'multipart/form-data'
import amqp from 'amqplib'; // Cliente RabbitMQ

const app = express();
const upload = multer({ dest: 'uploads/' }); // Salva temporariamente em disco

// Middleware para verificar o token JWT
import { verifyToken } from './authMiddleware'; 

// Conexão com RabbitMQ (deve ser gerenciada adequadamente)
let channel;
amqp.connect('amqp://localhost').then(conn => conn.createChannel()).then(ch => channel = ch);

/**
 * POST /upload
 * Recebe uma ou mais imagens. O usuário já deve estar autenticado.
 */
app.post('/upload', verifyToken, upload.array('photos'), async (req, res) => {
  if (!req.files || req.files.length === 0) {
    return res.status(400).send('Nenhuma foto enviada.');
  }

  try {
    for (const file of req.files) {
      // 1. Fazer o upload do arquivo para o S3/GCS a partir de file.path
      const storageUrl = await uploadToCloudStorage(file.path, file.filename);

      // 2. Criar um registro inicial no banco de dados com status "PENDING"
      const photoRecord = await db.photo.create({
        data: { userId: req.user.id, storageUrl, status: 'PENDING' }
      });

      // 3. Publicar uma mensagem na fila para o serviço de IA
      const message = {
        photoId: photoRecord.id,
        userId: req.user.id,
        storageUrl: storageUrl,
      };
      
      const queue = 'ia_processing_queue';
      await channel.assertQueue(queue, { durable: true });
      channel.sendToQueue(queue, Buffer.from(JSON.stringify(message)), { persistent: true });

      console.log(`[x] Foto ${photoRecord.id} enfileirada para processamento.`);
    }

    // 4. Retornar uma resposta imediata para o cliente
    res.status(202).json({ message: 'Upload recebido! Suas fotos estão sendo processadas.' });

  } catch (error) {
    console.error(error);
    res.status(500).send('Erro durante o processo de upload.');
  }
});

/**
 * O serviço de processamento de IA (worker) irá consumir as mensagens da 'ia_processing_queue',
 * executar a análise (CompreFace, Gemini), e atualizar o registro da foto no banco de dados
 * com os metadados e mudando o status para "COMPLETED".
 */
Design Conceitual (UI/UX)
Esta seção apresenta um guia de estilo visual e protótipos conceituais para as telas principais do Memora, focando em uma experiência de usuário limpa, intuitiva e acolhedora. O design utiliza uma paleta de cores suaves e um layout responsivo para garantir consistência entre dispositivos.

Sistema de Design
Paleta de Cores
Azul Principal

#4F46E5

Azul Claro

#C7D2FE

Bege Fundo

#F5F5F4

Cinza Texto

#374151

Cinza Suave

#E5E7EB

Tipografia
Fonte Principal: 'Inter', sans-serif

Título Principal (H1)

Título de Seção (H2)

Subtítulo (H3)

Corpo de texto e parágrafos.

Conceitos de Tela (React + Tailwind)
Tela Inicial (Dashboard)
A primeira tela que o usuário vê após o login. Um design limpo com um chamado à ação (CTA) proeminente para adicionar novas fotos e um resumo das memórias recentes.

// React + Tailwind CSS
function Dashboard() {
  return (
    <div className="p-8">
      <h2 className="text-3xl font-bold text-gray-800">Bem-vindo(a) de volta!</h2>
      <p className="mt-2 text-gray-600">Suas memórias estão esperando por você.</p>
      
      <div className="mt-8 text-center">
        <button className="bg-indigo-600 text-white font-bold py-3 px-6 rounded-lg shadow-lg hover:bg-indigo-700 transition">
          Adicionar Novas Fotos
        </button>
      </div>

      <div className="mt-12">
        <h3 className="text-xl font-semibold">Memórias Recentes</h3>
        {/* Grid de thumbnails das últimas fotos adicionadas */}
      </div>
    </div>
  );
}
Cadastro de Pessoas
Uma interface visual para o usuário ensinar a IA. O usuário faz o upload de algumas fotos de um familiar e dá um nome, criando um novo perfil para ser reconhecido.

// React + Tailwind CSS
function RegisterPerson() {
  return (
    <div className="p-8">
      <h2 className="text-2xl font-bold">Cadastrar um Familiar</h2>
      <input type="text" placeholder="Nome (ex: Papai, Maria)" className="w-full mt-4 p-3 border rounded-lg"/>
      
      <div className="mt-6 border-2 border-dashed border-gray-300 rounded-lg p-8 text-center">
        <p>Arraste e solte ou clique para selecionar as fotos de referência</p>
        <input type="file" multiple className="hidden" />
      </div>

      <div className="mt-6">
        <h4 className="font-semibold">Imagens de Referência:</h4>
        {/* Preview das imagens selecionadas em uma grade */}
      </div>
       <button className="mt-6 w-full bg-indigo-600 text-white font-bold py-3 px-6 rounded-lg">
          Salvar Pessoa
        </button>
    </div>
  );
}
Timeline Interativa
O coração do app. As fotos são agrupadas em cards mensais ou por eventos. O scroll infinito carrega mais memórias à medida que o usuário navega para o passado.

// React + Tailwind CSS
function Timeline() {
  const memories = [
    { month: "Julho 2024", event: "Festa Junina", images: [...] },
    { month: "Junho 2024", event: "Passeio no Parque", images: [...] },
  ];

  return (
    <div className="p-8 space-y-12">
      {memories.map(item => (
        <div key={item.month}>
          <h2 className="text-2xl font-bold mb-4">{item.month} - <span className="text-indigo-600">{item.event}</span></h2>
          <div className="grid grid-cols-2 md:grid-cols-4 gap-4">
            {/* Mapeia e renderiza as imagens (item.images) como thumbnails */}
          </div>
        </div>
      ))}
    </div>
  );
}
Tela de Busca
Uma interface minimalista com uma barra de busca proeminente que incentiva a pesquisa por linguagem natural, com a opção de usar a busca por voz.

// React + Tailwind CSS
function SearchScreen() {
  return (
    <div className="p-8 h-full flex flex-col items-center justify-center">
      <div className="w-full max-w-lg">
        <h2 className="text-3xl font-bold text-center">O que você quer lembrar hoje?</h2>
        <div className="mt-6 relative">
          <input 
            type="text" 
            placeholder="Digite ou fale sua busca..."
            className="w-full p-4 pr-12 text-lg border-2 border-gray-300 rounded-full focus:ring-indigo-500 focus:border-indigo-500"
          />
          <button className="absolute inset-y-0 right-0 flex items-center pr-4 text-gray-500">
            {/* Ícone de Microfone */}
          </button>
        </div>
        <p className="text-center text-sm text-gray-500 mt-4">
          Ex: "fotos do Davi sorrindo com a vovó em 2023"
        </p>
      </div>
    </div>
  );
}
Guia de Empacotamento e Publicação (Deploy)
Um roteiro técnico para containerizar a aplicação com Docker, realizar o deploy em uma plataforma de nuvem moderna como o Google Cloud Run, e garantir a segurança e a correta configuração do ambiente de produção.

1. Containerização com Docker
Usamos Docker para empacotar os serviços em contêineres, garantindo que o ambiente de desenvolvimento seja idêntico ao de produção. O `docker-compose` orquestra os serviços localmente.

# Exemplo de Dockerfile para um serviço Node.js (backend)
# Stage 1: Build
FROM node:18-alpine AS builder
WORKDIR /app
COPY package*.json ./
RUN npm install
COPY . .
RUN npm run build

# Stage 2: Production
FROM node:18-alpine
WORKDIR /app
COPY --from=builder /app/package*.json ./
COPY --from=builder /app/node_modules ./node_modules
COPY --from=builder /app/dist ./dist
CMD ["node", "dist/main.js"]
docker-compose.yml para Ambiente Local
Este arquivo define e conecta todos os serviços necessários para rodar o Memora na máquina do desenvolvedor.

version: '3.8'
services:
  backend:
    build: .
    ports:
      - "3000:3000"
    environment:
      - DATABASE_URL=postgresql://user:password@db:5432/memora
      - COMPREFACE_URL=http://compreface:8000
    depends_on:
      - db
      - compreface

  db:
    image: ankane/pgvector:v0.5.0 # Imagem do Postgres com a extensão pg_vector
    restart: always
    environment:
      - POSTGRES_USER=user
      - POSTGRES_PASSWORD=password
      - POSTGRES_DB=memora
    volumes:
      - postgres_data:/var/lib/postgresql/data

  compreface:
    image: exadel/compreface-api:1.1.0
    ports:
      - "8000:8000"
    environment:
      - "API_KEY=sua-chave-secreta-compreface"
    volumes:
      - compreface_data:/app/db

volumes:
  postgres_data:
  compreface_data:
2. Deploy na Nuvem (Google Cloud Run)
Google Cloud Run é uma plataforma serverless ideal para rodar contêineres. Ela escala automaticamente e simplifica a infraestrutura.

1. Build & Push da Imagem: Construa a imagem Docker e a envie para o Google Artifact Registry.
2. Deploy do Serviço Backend: Use o comando `gcloud run deploy` para publicar o serviço. Configure as variáveis de ambiente (chaves de API, URL do banco) diretamente no Cloud Run, usando o Secret Manager para dados sensíveis.
3. Configurar o Banco de Dados: Utilize o Google Cloud SQL para PostgreSQL como banco de dados gerenciado.
4. Hospedar CompreFace: Devido aos seus requisitos, o CompreFace pode ser hospedado em uma máquina virtual (Google Compute Engine) e acessado pelo backend através de uma VPC segura.
5. Configurar Domínio e HTTPS: O Cloud Run provê um domínio e certificado HTTPS automaticamente, que pode ser mapeado para um domínio customizado.
3. Boas Práticas de Segurança e Conformidade
Um checklist final para garantir que o aplicativo seja seguro e respeite a privacidade dos usuários.

JWT Seguro: Use chaves secretas fortes (armazenadas no Secret Manager), tokens de acesso com expiração curta e tokens de atualização (refresh tokens) para manter a sessão.
HTTPS Obrigatório: Todo o tráfego entre o cliente, API Gateway e serviços internos deve ser criptografado com TLS.
LGPD e Privacidade: Seja transparente sobre o uso de dados na política de privacidade. O uso de CompreFace auto-hospedado é um ponto forte, pois os dados de reconhecimento facial não saem da sua infraestrutura. Obtenha consentimento explícito do usuário para o cadastro de rostos.
Validação de Input: Valide e sanitize todas as entradas do usuário no backend para prevenir injeção de SQL, XSS e outros ataques.
Permissões Mínimas (IAM): Configure as permissões no Google Cloud para que cada serviço tenha acesso apenas aos recursos estritamente necessários para sua função.
Plano de Validação e Crescimento
Um roadmap estratégico para lançar, validar e crescer o Memora, focando na aquisição de usuários iniciais, coleta de feedback, modelo de negócio e evolução do produto.

Estratégia de Captação Beta (Meta: 100 Usuários)
Criação de uma landing page para capturar e-mails de interessados.
Divulgação em grupos de pais e mães no Facebook e WhatsApp.
Parceria com 5-10 micro-influenciadores digitais do nicho de parentalidade.
Oferecer benefícios exclusivos para os beta testers, como armazenamento extra gratuito vitalício.
Coleta de Feedback e Métricas de Uso
Feedback Qualitativo
Canal dedicado no Discord ou Slack para comunicação direta com os beta testers.
Entrevistas em vídeo com 10-15 usuários engajados para aprofundar o entendimento.
Formulários de feedback simples e diretos dentro do app após o uso de funcionalidades chave.
Métricas Quantitativas (KPIs)
Taxa de Ativação: % de usuários que cadastram pelo menos uma pessoa e enviam 10 fotos na primeira semana.
Engajamento: Número de fotos enviadas por usuário/semana e número de buscas realizadas.
Retenção: % de usuários que retornam ao app após 1, 7 e 30 dias (D1, D7, D30).
Acurácia da IA: Frequência com que os usuários corrigem as tags geradas pela IA.
Modelo de Monetização (Freemium)
Plano Gratuito
✓
Armazenamento limitado (ex: 5 GB).
✓
Cadastro de até 3 pessoas.
✓
Funcionalidades básicas de timeline e busca.
Plano Premium (Memora+)
✓
Armazenamento expandido (ex: 100 GB ou 1 TB).
✓
Cadastro ilimitado de pessoas.
✓
Análise de vídeos.
✓
Criação de álbuns automáticos e montagens de vídeo.
✓
Compartilhamento familiar com múltiplos usuários.
Outras Oportunidades
✓
Planos Familiares com contas conectadas.
✓
Compra avulsa de mais espaço de armazenamento.
✓
Serviços de impressão de álbuns de fotos.
Cronograma de Evolução (Próximos 6 Meses)
Meses 1-2: Lançamento Beta e Validação Core
Foco:

Garantir a estabilidade e performance do upload e processamento.
Coletar feedback intensivo e corrigir bugs críticos.
Validar a proposta de valor principal com os primeiros usuários.
Métrica Chave: Taxa de ativação > 40% e Retenção D7 > 20%.

Meses 3-4: Refinamento e Engajamento
Foco:

Implementar as 3-5 melhorias mais solicitadas pelos beta testers.
Desenvolver funcionalidades de engajamento, como 'Lembretes de Aniversário'.
Otimizar a performance da busca e da timeline.
Métrica Chave: Aumento de 15% no número de fotos enviadas por usuário.

Meses 5-6: Preparação para Lançamento Público
Foco:

Desenvolver a infraestrutura de pagamento e gestão de assinaturas.
Implementar a funcionalidade de importação de outras nuvens (Google Photos).
Refinar o processo de onboarding para novos usuários e preparar o marketing de lançamento.
Métrica Chave: Finalizar o fluxo de upgrade para o plano Premium e testar a conversão.

Documento de escopo gerado para o projeto Memora.
