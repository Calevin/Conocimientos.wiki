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
Aunque React Context es una herramienta útil para manejar estados globales, no siempre es la solución más adecuada. Una buena composición y la correcta ubicación del estado pueden hacer que sea innecesario utilizar Context. Se puede alcanzar una mayor eficiencia y simplicidad en la aplicación estructurando mejor los componentes y sus relaciones, lo cual optimiza la comunicación entre ellos sin recurrir al uso excesivo de Context.