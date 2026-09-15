# 1. Estructura de Branches 
```
main (versiones entregadas al profesor / producción --> version 1.0.0)
  │
  └── develop (integración continua de TODAS las funcionalidades del sprint actual)
         │
         └── nombreapellido (claudiafarias)
         │
         └── fix/descripcion (para modificacion se usan fix, improve, refactor, chore)
         │
         └── release (se suben los cambios al FINAL del sprint para preparar la entrega --> version 1.0.0)

```
## Nombre de ramas para modificaciones:
| Tipo | Nombre de rama| Situación |  
| --- | --- | --- |
| fix/ | `fix/error-login` | Corregir algo en código ya entregado |
| improve/ | `improve/filtros` | Mejorar una funcionalidad existente |
| refactor/ | `refactor/conexion-bd` | Refactorizar código sin cambiar funcionalidad |
| chore/ | `chore/actualizar-node` | Actualizar dependencias o documentación |


# 2. Flujo de trabajo Diario 
**Antes de empezar a trabajar en el codigo (apenas abris VS Code para realizar tu tarea)**  
```
git checkout develop
git pull origin develop
git checkout mi-rama 
```
   
**Durante la realizacion de una issue/task**   
``` 
git add .
git commit -m "descripción clara de lo que hice"
git push origin mi-rama
```

**Al finalizar issue/task**
1. Crear Pull Request (feature/mi-rama → develop)
2. Un compañero revisa el código
3. Hacer merge
4. Asociar el pull request con tu issue/task
5. Cambiar el estado de la issue/task en el tablero Kanban

# 3. Convenciones para mensajes de commit
| Tipo | Cuando usarlo | commit |
| --- | --- | --- |
| `feat` | Nueva funcionalidad | `feat: componente de busqueda` |
| `fix` | Corregir un error | `fix: error al conectar Node con MySQL` |
| `style` | Cambios de formato (espacios, indentación) | `style: ordenar imports` |
| `refactor` | Mejorar código sin cambiar funcionalidad | `refactor: simplificar función de búsqueda` |
| `chore` | Tareas de construcción, herramientas o librerías | `chore: instalacion Angular` |
| `update` | Actualizar algo | `update: dependencias` |
| `delete` | Borrar algo | `delete: imports no usados` |
| `docs` | Actualizar documentación | `docs: agregar diagrama de base de datos` |
| `revert` | Deshacer un commit anterior | `revert: volver login anterior` |

# 4. Kanban Projects
Puede ver nuestro flujo de trabajo en el Kanban de nuestro proyecto, donde subimos las Issues con las siguiente categorias:  
**US** : Historia de Usuario  
**TK-US00** : Subissue realacionada a una Historia de Usuario  
**TK** : Tareas en general     
[Kaban/Projects de Github](https://github.com/orgs/Webstars-ispc/projects/3/views/1)