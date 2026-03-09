# lab-hibrido-azure
Registro de avances en practicas y descubrimientos Az-Win11
# 🧪 Laboratorio Híbrido Azure + Hyper‑V

## 🎯 Objetivo del repositorio
Documentar paso a paso la configuración, pruebas y automatización de un entorno híbrido entre Hyper‑V y Azure, priorizando seguridad, trazabilidad y replicabilidad.

## 📁 Estructura del repositorio

/README.md
/docs/
  /semana1-redes/
  /semana2-rbac/
  /semana3-costos/
  /semana4-cli/
  /semana5-monitoreo/
/scripts/
  /powershell/
  /cli/
/plantillas/
  /roles.md
  /alertas.md
  /firewall.md


---

## 📅 Flujo de trabajo semanal

| Semana | Tema | Objetivo |
|--------|------|----------|
| 1 | Redes y NAT | Configurar red virtual, NAT y firewall interno en VM local |
| 2 | RBAC y Entra ID | Asignar roles y ámbitos en Azure Portal |
| 3 | Costos y alertas | Estimar precios, configurar presupuestos y alertas |
| 4 | Automatización | Repetir tareas con CLI y PowerShell |
| 5 | Monitoreo híbrido | Integrar VM local con Azure Monitor |

---

## ✅ Checklist de avance

### Semana 1: Redes
- [x] Crear VM en Hyper‑V
- [x] Configurar switch virtual interno
- [ ] Activar NAT
- [ ] Documentar reglas de firewall

### Semana 2: RBAC
- [ ] Crear grupo de recursos en Azure
- [ ] Asignar rol Reader a usuario
- [ ] Asignar rol Contributor a grupo
- [ ] Documentar ámbitos y roles

---

## 📌 Etiquetas recomendadas para commits

- `feat:` nueva funcionalidad o script
- `docs:` documentación agregada o actualizada
- `fix:` corrección de error
- `refactor:` mejora de estructura sin cambiar funcionalidad
- `chore:` tareas menores (formato, limpieza)

---

## 🔍 Cómo buscar contenido en el repositorio

- Usa `repo:tuusuario/lab-hibrido-azure NAT` en GitHub para buscar por tema.
- Consulta `docs/index.md` para navegar por semanas y módulos.
- Revisa `CHANGELOG.md` para ver evolución del laboratorio.

---

## 📚 Recursos externos

- [Microsoft Learn – Hyper‑V](https://learn.microsoft.com/es-es/training/modules/configure-manage-hyper-v/)
- [Microsoft Learn – DevTest Labs](https://learn.microsoft.com/es-es/azure/devtest-labs/devtest-lab-guidance-get-started)
- [Microsoft Learn – Entra ID y RBAC](https://learn.microsoft.com/es-es/azure/role-based-access-control/overview)
- [Calculadora de precios Azure](https://azure.microsoft.com/es-es/pricing/calculator/)

---

## 🧠 Filosofía del laboratorio

> Cada módulo debe ser replicable, bifurcable y trazable.  
> Cada error es una bifurcación documentable.  
> Cada script debe tener contexto, propósito y líneas editables.

---
## 🧭 Cómo replicar este laboratorio

1. Clona el repositorio: `git clone https://github.com/Adirv5/lab-hibrido-azure.git`
2. Revisa `/docs/index.md` para navegar por módulos.
3. Sigue el flujo semanal y marca tu progreso en el checklist.
4. Usa etiquetas de commit para documentar cada cambio.
5. Comparte bifurcaciones y mejoras usando pull requests.


