# Simulando um Ataque de Brute Force com Medusa e Kali Linux

**Autor:** Vitor Mendes Romão
**Bootcamp:** Santander - Cybersecurity, em parceria com a DIO (Digital
Innovation One)

Projeto prático de laboratório de segurança ofensiva, feito como desafio do
curso **DIO - Simulando um Ataque de Brute Force de Senhas com Medusa e Kali
Linux**, parte do **Bootcamp Santander Cybersecurity**. O objetivo foi montar
um ambiente controlado para entender e executar ataques de força bruta,
documentar o processo e propor medidas de mitigação.

> ⚠️ Este projeto foi realizado em ambiente de laboratório isolado, usando
> máquinas virtuais propositalmente vulneráveis (Metasploitable 2) para fins
> exclusivamente educacionais. Nenhuma técnica aqui foi aplicada contra
> sistemas de terceiros.

## Ambiente utilizado

- **Virtualização:** Oracle VirtualBox
- **Atacante:** Kali Linux 2026.3
- **Alvo:** Metasploitable 2
- **Rede:** adaptador Host-Only (`vboxnet0`), isolando as duas VMs da minha
  rede doméstica, com o Kali usando um segundo adaptador em NAT apenas para
  ter acesso à internet (atualizações, downloads de ferramentas).
- **Aplicação web alvo:** DVWA (Damn Vulnerable Web Application), hospedada
  na própria Metasploitable.

## O que foi feito

1. **Configuração do ambiente**
   Duas VMs no VirtualBox, conectadas na mesma rede host-only para que se
   enxergassem sem expor a Metasploitable (que é vulnerável de propósito) à
   minha rede real.

2. **Criação de wordlists**
   Listas simples de usuários e senhas comuns, em `wordlists/users.txt` e
   `wordlists/pass.txt`, usadas nos testes de força bruta.

3. **Ataques simulados**
   - Força bruta em **FTP** com Medusa.
   - Tentativas automatizadas no **formulário de login do DVWA**.
   - **Enumeração de usuários via SMB** e password spraying.

4. **Dificuldade encontrada e solução**
   O Medusa, em linha de comando simples, não lida bem com o token
   anti-CSRF do DVWA, o que gerava falsos positivos (tentativas marcadas
   como bem-sucedidas sem realmente terem funcionado). Para resolver isso,
   escrevi um script em Python (`scripts/dvwa_bruteforce.py`) que busca um
   token novo antes de cada tentativa de login, eliminando o problema.

5. **Validação e documentação**
   Todos os comandos usados, suas opções e o motivo de cada ajuste estão
   detalhados em [`comandos.md`](comandos.md).

## Estrutura do repositório

```
.
├── README.md              # este arquivo
├── comandos.md             # todos os comandos usados, explicados
├── scripts/
│   └── dvwa_bruteforce.py  # script Python com tratamento de token CSRF
├── wordlists/
│   ├── users.txt
│   └── pass.txt
└── images/                 # capturas de tela do processo
```

## Principais aprendizados

- Diferença entre força bruta simples, password spraying e credential
  stuffing.
- Limitações práticas de ferramentas de força bruta de linha de comando
  (Medusa, Hydra) contra formulários web protegidos por token CSRF.
- Como montar um laboratório seguro e isolado com VirtualBox para testes
  ofensivos.
- Importância de medidas de mitigação: bloqueio de tentativas, MFA, senhas
  fortes e monitoramento de logs.

## Recomendações de mitigação (resumo)

- Trocar senhas padrão por senhas fortes e únicas.
- Implementar bloqueio de conta após múltiplas tentativas falhas.
- Usar autenticação multifator.
- Monitorar e alertar sobre tentativas repetidas de login.

---

Projeto desenvolvido por **Vitor Mendes Romão**, para fins de estudo, como
parte do **Bootcamp Santander Cybersecurity (DIO)**, na trilha de Segurança
da Informação / Pentest.
