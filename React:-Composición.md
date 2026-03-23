## ¿Puede la composición sustituir a React Context?
Mientras que React Context permite compartir un estado global a través de un Provider y Consumer, la composición eficaz puede sustituir parte de su funcionalidad al estructurar adecuadamente los componentes. Este enfoque reduce la necesidad de insertar múltiples props a través de la jerarquía de componentes, permitiendo que el componente principal (como App) se comunique directamente con sus componentes secundarios.

```jsx
function App() {
  const sharedState = useState(initialState);

  return (
    <TodoHeader state={sharedState} />
    <TodoList state={sharedState} />
  );
}
```