# Produtização de um Modelo de Machine Learning (Pipeline MLOps End-to-End)

Estudo de caso e demonstração prática da arquitetura completa para colocar um modelo de Machine Learning em produção — desde a ingestão automatizada de dados e rastreamento de experimentos até o empacotamento em container e consumo via API em uma interface web.

📺 **[Assista à demonstração completa da arquitetura rodando no YouTube (15 min)](https://www.youtube.com/watch?v=_nyODerMITg)**

---

## 🎯 Objetivo e Visão de Processo
Mais do que treinar um algoritmo isolado, este projeto teve como foco estruturar um **fluxo automatizado, governado e reproduzível** para operacionalizar modelos preditivos:

1. **Ingestão e Tratamento Automatizados:** Download da base de dados e execução do pipeline de ETL sem intervenção manual.
2. **Treinamento e Governança de Experimentos:** Execução paralela de múltiplos algoritmos concorrentes com registro centralizado de métricas e parâmetros.
3. **Validação e Promoção Automática:** Seleção automática do modelo campeão com base na acurácia para evitar degradação em produção.
4. **Empacotamento e Disponibilização (Deploy):** Criação automatizada de imagem Docker expondo uma API REST (porta `5001`) pronta para integração com aplicações front-end.

*(Nota: Foi utilizado o dataset clássico do Titanic como massa de dados de referência para validar a engenharia e a orquestração do pipeline ponta a ponta.)*

---

## 🏗️ Arquitetura e Stack Tecnológica

O fluxo foi desenhado com trava de segurança entre etapas (*fail-fast*): se qualquer etapa apresentar falha, o pipeline interrompe a execução antes de promover um modelo inválido.

* **Orquestração (`Apache Airflow`):** Criação de DAG com `BashOperators` encadeando as etapas de *Download*, *ETL*, *Treinamento*, *Validação* e *Build Docker*.
* **Ciência de Dados (`Python` / `Scikit-Learn`):** Tratamento de valores nulos, duplicados, codificação de variáveis categóricas e treinamento comparativo de três modelos: **Regressão Logística**, **Random Forest** e **Redes Neurais**.
* **Rastreamento e Versionamento (`MLflow`):** Log automático de parâmetros, matriz de confusão e acurácia de cada execução, servindo como catálogo de decisão para promover o melhor modelo.
* **Containerização e Serviço (`Docker`):** Build automatizado de imagem Ubuntu + Python com todas as dependências necessárias para servir a API de inferência.
* **Integração e Consumo (`Postman` & `JavaScript Vanilla`):** Testes de endpoint via Postman e desenvolvimento de uma interface web leve (HTML/JS puro) para simular a consulta em tempo real por um usuário final.

---

## 📌 Nota sobre o Repositório
Este repositório documenta a arquitetura e o fluxo operacional demonstrados no vídeo acima, desenvolvido originalmente em ambiente de laboratório local.
