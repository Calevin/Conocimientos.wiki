 Los Portals "teletransportar" componentes entre nodos, manteniendo la estructura del componente principal. Esto resulta especialmente útil cuando se maneja contenido dinámico como modales o tooltips, donde el UI necesita aparecer fuera del contenedor principal.

### Ejemplo
¿Cómo se implementan los Portals en un proyecto React?

Para implementar Portals en un proyecto React primero se debe crear un nodo HTML adicional en el archivo index.html. Este nodo será el destino al que se teletransportará el contenido del componente. La implementación típica requiere las siguientes acciones:
1. Crear el nodo en HTML: Añadir un div con un ID único al archivo index.html. Por ejemplo <div id="modal"></div>.
2. Uso de react-dom.createPortal: Dentro del componente, usar react-dom.createPortal para definir qué contenido será teletransportado y a qué nodo HTML.

```jsx
import ReactDOM from 'react-dom';

function Modal({ children }) {
  return ReactDOM.createPortal(
    <div className="modal">
      {children}
    </div>,
    document.getElementById('modal')
  );
}
```