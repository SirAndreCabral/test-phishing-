# test-phishing-
# Análise de Engenharia Social e Phishing — Desafio DIO

![Badge DIO](https://img.shields.io/badge/Bootcamp-Cibersegurança%20DIO-blue)
![Badge Status](https://img.shields.io/badge/Status-Concluído-brightgreen)
![Badge Foco](https://img.shields.io/badge/Foco-Análise%20%26%20Defesa-informational)

## Sobre o Projeto
Este repositório documenta o estudo prático realizado durante o desafio de projeto da **DIO (Digital Innovation One)** sobre Engenharia Social e Phishing. 

Com o objetivo de compreender a anatomia desses ataques de forma ética, segura e controlada, utilizei ambientes isolados de virtualização (**Kali Linux no VirtualBox**) aliados aos laboratórios práticos da plataforma **TryHackMe** (*Phishing Analysis Fundamentals*), analisando como páginas falsas e vetores de engenharia social operam e quais mecanismos técnicos permitem detectá-los e bloqueá-los.

> **Aviso Legal:** Todo o conteúdo documentado neste repositório possui finalidade estritamente educacional e defensiva. Nenhuma infraestrutura real ou página de terceiros foi clonada ou exposta.

---

## Anatomia do Ataque (O que foi analisado)

Durante os estudos teóricos e práticos em laboratório, foram identificados os principais pilares de um ataque de Phishing focado em captura de credenciais (*Credential Harvesting*):

1. **Gatilhos Psicológicos (Engenharia Social):**
   * Criação de senso de urgência, medo (ex: *"sua conta será bloqueada em 24h"*) ou curiosidade para induzir a vítima a agir sem verificar a autenticidade da mensagem.
2. **Manipulação de URLs e Domínios:**
   * Uso de *typosquatting* (troca sutil de caracteres no domínio), subdomínios enganosos ou encurtadores de link para disfarçar o destino real da requisição.
3. **Clonagem de Interface e Redirecionamento de Formulário:**
   * Replicação visual (HTML/CSS) de páginas de login legítimas, alterando o destino de envio do formulário (`<form action="...">`) para um servidor controlado pelo atacante via requisições `HTTP POST`.
4. **Ausência de Criptografia e Certificados Válidos:**
   * Páginas hospedadas localmente ou em domínios não legítimos carecem de certificados TLS assinados por uma Autoridade Certificadora (CA) confiável para a marca original, gerando alertas nos navegadores modernos.

---

## Ambiente de Estudo e Evidências

* **Sistema Operacional de Análise:** Kali Linux (VirtualBox — rede isolada)
* **Laboratório Prático:** TryHackMe (*Phishing Analysis Fundamentals*)
* **Ferramentas de Inspeção:** DevTools do navegador (inspeção de código-fonte HTML e requisições de rede) e análise de cabeçalhos.

---

## Contramedidas e Defesa (Visão Blue Team)

Compreender como o atacante estrutura a página falsa permite aplicar barreiras eficazes de proteção:

* **Autenticação Multifator Resistente a Phishing (FIDO2 / Passkeys):** Diferente de códigos SMS ou aplicativos TOTP comuns, chaves criptográficas vinculam a autenticação ao domínio real no navegador. Mesmo que o usuário digite a senha em uma página falsa, o segundo fator bloqueia o acesso.
* **Uso de Gerenciadores de Senhas:** Gerenciadores verificam rigorosamente o domínio exato antes de preencher credenciais automaticamente. Se a URL for falsa, o preenchimento automático não ocorre, alertando o usuário.
* **Autenticação de E-mail (SPF, DKIM e DMARC):** Políticas configuradas no DNS que impedem que atacantes enviem e-mails falsificando o domínio oficial de uma organização.
* **Análise de Cabeçalhos e Sandboxing:** Inspeção de links suspeitos em ambientes isolados antes do clique e monitoramento contínuo de tráfego anômalo.

---

## Referências
* [DIO - Digital Innovation One](https://www.dio.me/)
* [TryHackMe - Phishing Analysis Fundamentals](https://tryhackme.com/)
* [OWASP - Phishing](https://owasp.org/www-community/attacks/Phishing)