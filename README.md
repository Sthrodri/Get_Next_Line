# Get Next Line

Função em C que lê uma linha de um File Descriptor (FD) por vez.

## 🚀 Como Usar

Compile com as flags obrigatórias e defina o `BUFFER_SIZE`:

```bash
cc -Wall -Wextra -Werror -D BUFFER_SIZE=42 get_next_line.c get_next_line_utils.c main.c

```

## 🛠️ Protótipo

```c
char *get_next_line(int fd);

```

* **Retorno:** A linha lida (incluindo `\n`) ou `NULL` se houver erro ou fim do arquivo.
* **Memória:** A linha retornada deve ser liberada com `free()`.

## 💡 Lógica de Implementação

1. **Leitura:** Lê `BUFFER_SIZE` bytes do arquivo até encontrar um `\n` ou o fim do arquivo.
2. **Stash (Static):** Usa uma variável estática para armazenar o que sobrou no buffer após a linha atual ser extraída.
3. **Extração:** Aloca e retorna apenas a linha atual.
4. **Limpeza:** Atualiza a variável estática para a próxima chamada.

## ⚠️ Checklist de Defesa

* [ ] **Leaks:** `valgrind --leak-check=full` deve estar limpo.
* [ ] **Estática:** Apenas uma variável estática (para a versão obrigatória).
* [ ] **Flags:** Deve compilar perfeitamente com `-Wall -Wextra -Werror`.
* [ ] **Invalid FD:** Deve retornar `NULL` se o FD for inválido ou se a leitura falhar.# Get_Next_Line
