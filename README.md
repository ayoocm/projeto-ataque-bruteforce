# Simulação: Cenário de ataque de Brute Force com Kali Linux e Medusa

Projeto da DIO com o objetivo de desenvolver um teste de segurança utilizando máquinas virtuais para compreender, na prática, como funcionam os ataques de força bruta, a exploração de credenciais fracas e as falhas nos mecanismos de autenticação, analisar os riscos encontrados, compreender como essas vulnerabilidades podem comprometer sistemas e apresentar soluções para reduzir as possibilidades de ataques.

O desenvolvimento será realizado utilizando o **Kali Linux** como máquina de auditoria, o **Metasploitable 2** como servidor vulnerável e o **DVWA** como aplicação web para simulação de falhas de autenticação. Toda a atividade deverá acontecer em um ambiente isolado, criado exclusivamente para fins educacionais, sem direcionar tentativas de acesso a sistemas externos.

# Atividades realizadas:
## Etapa 1
Executei

```medusa -d```

para apresentar os módulos de autenticação reconhecidos pela ferramenta.

## Etapa 2:
Iniciei a criação dos dois arquivos contendo nomes de usuário e senhas comuns que seriam necessárias para a simulação.
- usuários
```echo -e “user\nmsfadmin\nadmin\nroot” > user.txt```
- senhas
```echo -e “123456\npassword\nqwerty\nmsfadmin” > pass.txt```

## Etapa 3:
Executei o ataque utilizando o protocolo http com medusa e hydra

```medusa -h <IP_ALVO> -U user.txt -P pass.txt -M http -t 6```

<img width="646" height="513" alt="image" src="https://github.com/user-attachments/assets/e682e9a2-4347-46d4-970d-9d085e846e1b" />


> Parâmetros:
>
> -h: Endereço IP do host alvo.
>
> -U: Arquivo com lista de usuários (usuarios.txt).
>
> -P: Arquivo com a lista de senhas a serem testadas (senhas.txt).
>
> -M: Módulo do protocolo atacado.
>
> -t 6: Quantidade de threads simultâneas.

No resultado, o medusa foi capaz de identificar algumas credenciais, realizando a varredura com sucesso, exemplo:

> ACCOUNT FOUND: [http] Host: 192.168.44.172 User: admin Password: password [SUCCESS]

## Etapa 4:
Com as credenciais obtidas, validei o acesso adentrando com sucesso o formulário DVWA.

<img width="859" height="691" alt="image" src="https://github.com/user-attachments/assets/a686d83c-fe64-44f8-8e2d-b55d491d4d89" />

# Análise de aprendizado:
A realização dos testes no ambiente controlado demonstrou como mecanismos de autenticação podem ser comprometidos quando não apresentam proteções suficientes contra tentativas automatizadas de acesso. Durante o experimento, foi possível observar comportamentos que fragilizam a segurança de grandes sistemas e, num cenário onde um ataque possa ser bem sucedido, gera grandes impactos.

Nesse contexto, o Hydra e o Medusa permitiram testar combinações de usuários e senhas de maneira organizada, reduzindo significativamente o esforço manual necessário para realizar esse tipo de auditoria, além de que, diferente do processo realizado nesse teste, onde utilizei exemplos de credencial genéricos, em cenários reais os atacantes podem ser bem mais precisos e próximos de uma grade de acerto.

Um aspecto observado durante o processo foi a vulnerabilidade da aplicação HTTPS. Embora esse protocolo represente um avanço significativo na proteção das comunicações, garantindo criptografia dos dados transmitidos entre cliente e servidor, sua utilização não impede, por si só, ataques de força bruta. O HTTPS protege as informações durante o transporte, dificultando sua interceptação e leitura por terceiros, mas não garante que as credenciais utilizadas sejam fortes ou que o sistema possua mecanismos eficientes para controlar tentativas de autenticação.

Também é importante considerar que o sucesso de uma tentativa automatizada não significa necessariamente que o protocolo HTTPS esteja comprometido. Nesse caso, a fragilidade está principalmente na lógica de autenticação e nas políticas de controle de acesso implementadas pela aplicação.

# Conclusão e propostas de segurança:
O projeto serviu grandemente para meu entendimento sobre os impactos que a negligência de recursos básicos de segurança tem num ambiente vulnerável, no fim compreendi principalmente, que apesar dos sistemas e protocolos implementarem ferramentas de segurança, o sistema permanece aberto a ataques uma vez que os usuários não tomam as devidas medidas de segurança, algumas delas sendo:

•	Utilizar senhas fortes e imprevisíveis.

•	Implementar autenticação multifator (MFA).

•	Limitar tentativas de autenticação.

•	Monitorar logs de acesso.

•	Desabilitar serviços desnecessários.

•	Utilizar protocolos seguros.

