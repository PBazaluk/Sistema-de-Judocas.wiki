# Casos de Teste: E1 - Adicionar Aluno


# Tabela Cenário: E1 - Adicionar Aluno

![image](https://github.com/user-attachments/assets/4d44a0b8-7089-409b-8645-82c2410c4bad)



# Tabela Decisão: E1 - Adicionar Aluno

![image](https://github.com/user-attachments/assets/1cfc5e1c-18dd-46eb-b0fa-e0e69d7e0340)






## Identificador do Teste:
**Text01**

## Descrição:
O aluno é adicionado com sucesso.

## Pré-condições:
O aluno não possuir cadastro.

## Ações do Usuário:
O usuário fará o preenchimento do formulário em todos os campos de forma correta.

## Pós-condições:
O sistema recebeu os dados do aluno.

## Critérios de Sucesso:
1. O sistema verifica se todos os dados obrigatórios foram preenchidos.
2. O sistema verifica se não existem dados inválidos.
3. O sistema registra o aluno.

---

# Teste

![image](https://github.com/user-attachments/assets/a0c5f01b-45e3-423f-a7dd-a13d87f146b6)

## Resultado:
- **Aluno foi cadastrado com sucesso.**
- **Teste bem-sucedido.**


![image](https://github.com/user-attachments/assets/a35fe8d3-9839-4386-a64d-054360917934)



## Identificador do Teste:
**Text02**

## Descrição:
O aluno não consegue confirmar registro pois não preencheu todos os dados obrigatórios.

## Pré-condições:
O aluno não possuir cadastro.

## Ações do Usuário:
O usuário fará o preenchimento do formulário sem preencher o campo de CPF.

## Pós-condições:
O sistema indica que o cadastro do aluno não pode ser realizado.

## Critérios de Sucesso:
1. O sistema verifica se todos os dados obrigatórios foram preenchidos.
2. O sistema não realiza o cadastro do aluno.

---

# Teste


![image](https://github.com/user-attachments/assets/320d5505-9a52-40a0-9ac9-f1a0fdf9f9c2)


## Resultado:
- **O teste falhou, pois o aluno, mesmo sem preencher o CPF, conseguiu realizar o cadastro.**

![image](https://github.com/user-attachments/assets/4bde035e-aacb-4a48-bc9b-8225ae88de16)



## Identificador do Teste:
**Text03**

## Descrição:
O aluno não consegue confirmar registro pois digitou dados inválidos.

## Pré-condições:
O aluno não possuir cadastro.

## Ações do Usuário:
O usuário fará o preenchimento do formulário inserindo dados inválidos na data de nascimento.

## Pós-condições:
O sistema verifica que o aluno digitou dados incorretos e não realiza o cadastro.

## Critérios de Sucesso:
1. O sistema verifica se não existem dados inválidos.
2. O sistema não realiza o cadastro do aluno.

---

# Teste:
- **Data de Nascimento:** ABC

![image](https://github.com/user-attachments/assets/154a74c7-1f6f-4a35-bf11-326e11502480)

## Resultado:
- **Teste falhou, pois mesmo preenchendo o campo Data de Nascimento com um valor inválido, o aluno foi cadastrado.**

![image](https://github.com/user-attachments/assets/3a711f7b-579f-494e-9189-12ac809523d3)


---------------------------------------------------------------------------------------------------------------------------------------------------------

# Tabela Cenário: E2 - Buscar Aluno

![image](https://github.com/user-attachments/assets/69740fb5-e228-40ea-9d88-bf91d75bbfe7)


---

# Tabela Decisão: E2 - Buscar Aluno

![image](https://github.com/user-attachments/assets/78a9e486-c378-442b-8c2c-2a88efa13097)


---


## Identificador do Teste:
**Text01**

## Descrição:
O secretário faz uma busca de aluno bem-sucedida.

## Pré-condições:
O aluno possuir cadastro.

## Ações do Usuário:
O usuário realiza a busca inserindo o nome do aluno e/ou seu registro FPIJ e seleciona "Buscar".

## Pós-condições:
O sistema exibe o aluno.

## Critérios de Sucesso:
1. O usuário digitar um nome de aluno ou registro FPIJ que estejam registrados.
2. O sistema mostra o aluno pesquisado.

---

# Teste:
- **Busca do aluno como nome "Reis"**

![image](https://github.com/user-attachments/assets/a2b11739-4a30-430d-9f92-c042dd795573)



## Resultado:
- **Sucesso no teste, o aluno com nome "Reis" foi encontrado.**

![image](https://github.com/user-attachments/assets/6109374f-2d81-4d2c-8b64-838b226bb365)



## Identificador do Teste:
**Text02**

## Descrição:
O secretário faz uma busca de aluno mal-sucedida.

## Pré-condições:
O aluno não possuir cadastro.

## Ações do Usuário:
O usuário realiza a busca inserindo o nome do aluno e/ou seu registro FPIJ e seleciona "Buscar".

## Pós-condições:
O sistema não exibe o aluno.

## Critérios de Sucesso:
1. O usuário digitar um nome de aluno ou registro FPIJ que não estejam registrados.
2. O sistema notificar que não encontrou aluno.

---

# Teste Realizado:

- **Nome:** "Romario" (que não foi registrado)

![image](https://github.com/user-attachments/assets/6151b3c3-e2bc-406d-a005-c84473739259)


## Resultado:
- **Falha, o sistema não notificou o usuário.**

![image](https://github.com/user-attachments/assets/8785e8a8-840a-49d1-b697-c5a8703fcff8)

---------------------------------------------------------------------------------------------------------------------


# Tabela Cenário: E3 – Atualizar Aluno


![image](https://github.com/user-attachments/assets/2aafb69d-18d8-4d6e-8039-4d266290a092)



---

# Tabela Decisão: E3 – Atualizar Aluno

![image](https://github.com/user-attachments/assets/68774344-3e55-4ed9-a339-4ab74c3f1b59)




---

# Casos de Teste: E3 – Atualizar Aluno

## Identificador do Teste:
**Text01**

## Descrição:
O usuário pretende atualizar o número de celular do aluno Robson.

## Pré-condições:
O aluno possuir cadastro.

## Ações do Usuário:
O usuário pesquisa pelo nome do aluno Robson, insere o novo número de telefone (5145165151) no campo telefone e clica para atualizar os dados.

## Pós-condições:
O sistema atualiza o número de telefone do usuário Robson.

## Critérios de Sucesso:
1. O usuário Robson possuir cadastro.
2. O sistema atualizar o telefone.

---

# Realização do Teste:
- **Novo número de telefone:** 5145165151


![image](https://github.com/user-attachments/assets/b60d913f-1a80-4a89-8a15-3ba778bafc4e)



![image](https://github.com/user-attachments/assets/36605089-1747-4d1e-ad84-a87622a64284)



## Resultado:
- **Teste realizado com sucesso, o usuário Robson teve seu telefone atualizado.**


![image](https://github.com/user-attachments/assets/4e74e733-9abd-4632-8ec0-d3bd0b4bb0de)





## Identificador do Teste:
**Text02**

## Descrição:
O usuário fornece dados inválidos na atualização.

## Pré-condições:
O aluno possuir cadastro.

## Ações do Usuário:
O usuário insere um valor inválido no campo data.

## Pós-condições:
O sistema não atualiza os dados do aluno.

## Critérios de Sucesso:
1. O usuário não conseguir atualizar os dados do aluno.

---

# Teste Realizado:
- **Atualizar data de nascimento para um valor inválido**
  - **Data de Nascimento:** "ABC"


![image](https://github.com/user-attachments/assets/998d2ff5-7b3e-412f-a6bc-c056807ff366)


## Resultado:
- **O teste falhou, o dado foi atualizado mesmo com um valor inválido.**


![image](https://github.com/user-attachments/assets/ee809f72-1b8c-4630-adbe-85e7db88558c)





## Identificador do Teste:
**Text03**

## Descrição:
O usuário não fornece todos os dados obrigatórios de atualização do aluno.

## Pré-condições:
O aluno possuir cadastro.

## Ações do Usuário:
O usuário deixa o campo de CPF em branco.

## Pós-condições:
O sistema não atualiza os dados do aluno.

## Critérios de Sucesso:
1. O usuário não conseguir atualizar os dados do aluno.

---

# Teste Realizado:
- **Campo CPF em branco**

![image](https://github.com/user-attachments/assets/748e69fc-5683-4a0c-9719-9dd7e5dba5fd)



## Resultado:
- **Falhou, mesmo com o CPF em branco, os dados foram atualizados.**


![image](https://github.com/user-attachments/assets/4ff7f7d7-24ad-47a4-95de-968b43d761fe)


---------------------------------------------------------------------------------------------------------------------------------------------------------


# Casos de Teste: E4 - Adicionar Professor

# Tabela Cenário: E4 - Adicionar Professor

![image](https://github.com/user-attachments/assets/297db3b2-a71a-4155-a0d5-dae80d8baaf4)



# Tabela Decisão: E4 - Adicionar Professor



![image](https://github.com/user-attachments/assets/8fd2673b-34ff-4c73-a48b-c9e4f0f5d588)





## Identificador do Teste:
**Text01**

## Descrição:
O usuário faz um cadastro de um professor não registrado.

## Pré-condições:
O professor não possuir cadastro.

## Ações do Usuário:
O professor informa que não possui cadastro como aluno e preenche os campos com dados válidos.

## Pós-condições:
Cadastro realizado com sucesso.

## Critérios de Sucesso:
1. O professor ser cadastrado com sucesso.

---

# Teste Realizado:

![image](https://github.com/user-attachments/assets/f2b41f49-d274-4b55-9bc2-d275a4c055f4)



## Resultado:
- **Sucesso, o professor foi cadastrado com sucesso.**


![image](https://github.com/user-attachments/assets/3536d5c1-f1e1-4a3f-b27c-14f22a13928e)




## Identificador do Teste:
**Text02**

## Descrição:
O usuário faz um cadastro de professor já registrado como aluno.

## Pré-condições:
O professor possuir cadastro como aluno.

## Ações do Usuário:
1. O usuário seleciona que o professor já possui cadastro como aluno.
2. O usuário seleciona a opção "Buscar Afiliado".
3. O sistema mostra a tela de busca dos filiados.

## Pós-condições:
- Mostrar a lista de professores afiliados.
- Permitir buscar pelo nome do filiado.

## Critérios de Sucesso:
1. Mostrar a lista de professores afiliados.
2. Abrir a tela de filiados corretamente.

---

# Teste Realizado:

- **Professor:** Robson, já registrado como aluno.

## Resultado:
- **Falha:** O sistema abriu uma busca de professor, e não a tela de afiliados como esperado.

![image](https://github.com/user-attachments/assets/5f541f1f-f696-4f25-8dc5-338e355446f6)






## Identificador do Teste:
**Text03**

## Descrição:
O usuário faz um cadastro de professor não registrado como aluno e escreve dados inválidos.

## Pré-condições:
O professor não possuir cadastro como aluno.

## Ações do Usuário:
1. O usuário seleciona que o professor não possui cadastro como aluno.
2. O usuário seleciona a opção **Cadastro**.
3. O usuário preenche o formulário e insere um valor inválido no campo de **Data de Nascimento**: `"acvb"`.

## Pós-condições:
1. O sistema não realiza o cadastro.
2. O sistema notifica o usuário sobre o valor inválido.

## Critérios de Sucesso:
1. O sistema deve impedir o cadastro com dados inválidos.
2. O sistema deve notificar o usuário sobre o valor inválido inserido.

---

# Teste Realizado:

- **Cadastro de:** Roger.
- **Campo de Data de Nascimento preenchido com:** `"acvb"`.

![image](https://github.com/user-attachments/assets/c0069786-b9a4-48cc-b196-fdd4dee637fa)


## Resultado:
- **Falha:** O cadastro foi realizado, e o sistema não notificou o usuário sobre o valor inválido.

![image](https://github.com/user-attachments/assets/1c60c756-164c-44eb-9e26-de91b24352f8)



### Identificador do teste: Text04

**Descrição:** O usuário faz um cadastro de professor não registrado como aluno e não preenche todos os campos obrigatórios.

**Pré-condições:** O professor não possuir cadastro como aluno.

**Ações do usuário:**  
1. O usuário seleciona que o professor não possui cadastro como aluno.  
2. O usuário escolhe a opção **Cadastro**.  
3. O usuário preenche o formulário, mas deixa o campo obrigatório **CPF** em branco.  

**Pós-condições:**  
- O sistema não realiza o cadastro.  
- O sistema notifica o usuário sobre o campo obrigatório não preenchido.

**Critérios de sucesso:**  
1. O sistema deve impedir o cadastro sem o preenchimento dos campos obrigatórios.  
2. O sistema deve notificar o usuário sobre o campo obrigatório ausente.

---

### Teste Realizado:
**Cadastro do Professor:** Rodrigo  
**Campo CPF:** Em branco  

![image](https://github.com/user-attachments/assets/c7ca8da5-13f8-4313-a0e6-17cc344f8a65)

---

### Resultado:
**Falha:** O sistema permitiu o cadastro do professor mesmo com o campo obrigatório **CPF** em branco e não notificou o usuário sobre o dado ausente.



![image](https://github.com/user-attachments/assets/32bb9f36-c51c-44b2-8694-bd8f385f7349)


--------------------------------------------------------------------------------------------------------

### Tabela Cenário: E5 - Buscar Professor

![image](https://github.com/user-attachments/assets/8b6d0eff-50d1-4d48-bf1b-d40fdb6adb8e)


---

### Tabela Decisão: E5 - Buscar Professor


![image](https://github.com/user-attachments/assets/253e551f-74f0-40c4-9d35-943a913cf6ae)


---

### Casos de Teste: E5 - Buscar Professor

**Identificador do teste:** Text01  

**Descrição:** Buscar professor cadastrado.  

**Pré-condições:**  
O professor deve possuir cadastro no sistema.

**Ações do usuário:**  
1. O usuário seleciona a opção **“Pesquisar Professor”**.  
2. O usuário fornece os dados conhecidos sobre o professor.  
3. O secretário seleciona a opção **“Buscar”**.  

**Pós-condições:**  
O sistema exibe o resultado da busca do usuário.

**Critérios de sucesso:**  
1. O professor buscado deve possuir registro no sistema.  
2. O sistema exibe as informações do professor cadastrado.  

---

### Teste Realizado:
**Professor buscado:** Valmir (já cadastrado). 

![image](https://github.com/user-attachments/assets/e84ffd43-8ecb-49f7-a4c9-f682a9c3b31a)
 

---

### Resultado:
**Sucesso:** O sistema encontrou o professor Valmir.




![image](https://github.com/user-attachments/assets/b715f7b6-6d96-480c-873b-69dc8539b3ae)




**Identificador do teste:** Text02  

**Descrição:** O professor não foi encontrado na busca.  

**Pré-condições:**  
O professor não deve possuir cadastro no sistema.

**Ações do usuário:**  
1. O usuário seleciona a opção **“Pesquisar Professor”**.  
2. O usuário fornece o nome do professor que não está cadastrado no sistema.  

**Pós-condições:**  
1. O sistema informa que o professor buscado não existe.

**Critérios de sucesso:**  
1. O professor buscado não deve possuir registro no sistema.  
2. O sistema deve informar que nenhum professor foi encontrado.  

---

### Teste Realizado:
**Professor buscado:** Roger (não cadastrado).  
![image](https://github.com/user-attachments/assets/81340254-8666-4762-acc2-c03b2f4970bc)

---

### Resultado:
**Falha:** O sistema não encontrou o professor na lista, mas também não sinalizou que o professor não foi encontrado.


![image](https://github.com/user-attachments/assets/acb2797b-abe3-4a61-8da1-49cd3fb14133)



# Tabela Cenário: E6 – Atualizar Professor

![image](https://github.com/user-attachments/assets/e080650a-a782-4381-8464-df0a853d2f8f)

---

# Tabela Decisão: E6 – Atualizar Professor

![image](https://github.com/user-attachments/assets/47e3df6e-293f-4d83-9c39-7e5f189b8fc9)



---

# Casos de Teste: E6 – Atualizar Professor

## Identificador do Teste:
**Text01**

## Descrição:
O usuário atualiza os dados de um professor já cadastrado no sistema.

## Pré-condições:
O professor deve possuir cadastro ativo no sistema.

## Ações do Usuário:
1. O usuário seleciona o professor a ter seu cadastro atualizado.
2. O usuário fornece novos dados para a atualização, seguindo os campos especificados.

## Pós-condições:
1. O cadastro do professor deve ser atualizado com sucesso.
2. O sistema deve notificar o usuário sobre a conclusão da atualização.

## Critérios de Sucesso:
1. O sistema realiza a atualização do cadastro do professor.
2. O sistema notifica o usuário de que a atualização foi concluída com sucesso.

---

### Teste Realizado:
- **Atualização realizada em:** Telefone do professor.
- **Novo valor inserido:** `53453424`.

![image](https://github.com/user-attachments/assets/4c0d26b7-b9a6-45f2-8fe6-2fa8f4eb1732)



---

### Resultado:
- **Sucesso:** Os dados foram atualizados corretamente, e o sistema notificou o usuário sobre a conclusão da atualização.


![image](https://github.com/user-attachments/assets/3ab346d3-db96-47ac-8fa0-8297b3639ad5)




## Identificador do Teste:
**Text02**

## Descrição:
O usuário tenta atualizar os dados de um professor que não está cadastrado no sistema.

## Pré-condições:
O professor não deve possuir cadastro no sistema.

## Ações do Usuário:
1. O usuário seleciona a opção de atualizar professor.
2. O usuário busca o professor pelo nome **Cleiton**, que não possui cadastro.

## Pós-condições:
1. O sistema deve informar que o professor não foi encontrado.

## Critérios de Sucesso:
1. O professor buscado não é encontrado no sistema.
2. O sistema notifica o usuário de forma clara que o professor não está cadastrado.

---

### Teste Realizado:
- **Busca realizada para o professor:** Cleiton.
- **Cadastro inexistente.**

![image](https://github.com/user-attachments/assets/497315a6-5036-42eb-9f0f-28aa92fd12c9)



---

### Resultado:
- **Falha:** O sistema não encontrou o professor Cleiton, mas não notificou o usuário de que o professor não foi encontrado.

![image](https://github.com/user-attachments/assets/93bff5a1-726c-4b46-8459-8e62dcf452ae)




# Casos de Teste: E6 – Atualizar Professor

## Identificador do Teste:
**Text03**

## Descrição:
O usuário tenta atualizar os dados de um professor e fornece dados inválidos.

## Pré-condições:
O professor deve possuir cadastro no sistema.

## Ações do Usuário:
1. O usuário tenta atualizar a **Data de Nascimento** do professor com um valor inválido: `"ABC"`.

## Pós-condições:
1. O sistema não deve realizar a atualização dos dados do professor.
2. O sistema deve notificar o usuário sobre o erro de dados inválidos.

## Critérios de Sucesso:
1. O sistema não permite a atualização com dados inválidos.
2. O usuário recebe uma notificação informando sobre o erro de dado inválido.

---

### Teste Realizado:
- **Campo Atualizado:** Data de Nascimento.
- **Valor Inserido:** `"ABC"` (inválido).


![image](https://github.com/user-attachments/assets/f3a0525e-afbd-4628-80be-ab8f4e7fcd40)


---

### Resultado:
- **Falha:** Mesmo com a inserção de dados inválidos, o professor conseguiu realizar a atualização. O sistema não notificou o usuário sobre o erro de dado inválido.



![image](https://github.com/user-attachments/assets/e19afef2-4de1-41ec-8044-b8331f836fce)


## Identificador do Teste:
**Text04**

## Descrição:
O usuário tenta atualizar os dados de um professor, mas não fornece todos os dados obrigatórios.

## Pré-condições:
O professor deve possuir cadastro no sistema.

## Ações do Usuário:
1. O usuário tenta atualizar os dados do professor, mas deixa o campo **CPF** em branco.

## Pós-condições:
1. O sistema não deve permitir a atualização dos dados do professor devido à falta de um dado obrigatório.
2. O sistema deve notificar o usuário sobre o campo obrigatório não preenchido.

## Critérios de Sucesso:
1. O sistema não deve permitir a atualização sem todos os dados obrigatórios.
2. O usuário deve receber uma notificação informando que o campo **CPF** não foi preenchido.

---

### Teste Realizado:
- **Campo de CPF:** Deixado em branco.

![image](https://github.com/user-attachments/assets/fd5ef964-b764-4af4-9aa9-b86cd6f2f5d1)


---

### Resultado:
- **Falha:** O usuário conseguiu atualizar os dados do professor, e o sistema notificou erroneamente que a atualização foi bem-sucedida, mesmo com o campo obrigatório não preenchido.


![image](https://github.com/user-attachments/assets/7005ef25-3b84-437c-8a4c-b7da1f3c1725)


