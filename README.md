# anotacoes_azure_ia

## Objetivo

Registrar a prática com **Azure AI Services**, usando **modelos pré-treinados** para **PNL** e **Voz**.

---

## 1. Setup & Arquitetura (Consumo de APIs)

### 1.1. Recursos e Acesso

| Componente        | Função                                 | Observação                                                  |
| :---------------- | :------------------------------------- | :---------------------------------------------------------- |
| **Recurso Usado** | **Azure AI Service** (Cognitivo/Geral) | Modelo já vem pré-treinado, não precisa de Azure ML.        |
| **Acesso**        | **Endpoint REST** (URL)                | Forma padrão de comunicação de apps externos com o serviço. |
| **Segurança**     | **Chave de API**                       | Garante que só quem tem autorização consiga usar o serviço. |

### 1.2. Vantagem Prática

* **Rápido:** Pronto pra usar na hora.
* **Foco:** Você concentra no **prompt e integração da API**, não em treinar dataset do zero.

---

## 2. LAB 1: Language Studio (PNL)

**Foco:** Analisar e classificar texto humano (Classificação).

### 2.1. Análise de Sentimento 💬

* **Teste Importante:** Frases com sentimentos mistos (positivo e negativo juntos).
* **O que percebi:** O modelo entende bem o contexto, identificando a polaridade (ex: "adorei o design" vs "odiei o preço"), e dá um *score* geral neutro/misto.

### 2.2. Mineração de Entidades Chave

* **Função:** Transforma texto bagunçado em **dados estruturados** (pessoas, lugares, organizações).
* **Aplicação:** Super útil pra **mineração de conhecimento** e organizar grandes volumes de texto.

---

## 3. LAB 2: Speech Studio (Fala e Voz)

**Foco:** Converter mídia e interagir por voz.

### 3.1. Fala para Texto 🗣️

* **Input:** Áudio.
* **Output:** Texto transcrito.
* **Conceito:** O modelo mapeia fonemas e palavras, transformando a voz em texto pronto pra usar.

### 3.2. Texto para Fala

* **Função:** Criar **vozes neurais** a partir de texto.
* **Aplicação:** Assistentes de voz e melhorar **acessibilidade** em apps.

---

## 🎓 Aprendizado Chave (AI-900)

* **Azure AI Services** (Language/Speech Studio) **≠** **Azure Machine Learning**.
* **AI Services** é o jeito rápido de usar IA pronta.
* **ML** é a plataforma completa pra treinar e gerenciar modelos.
