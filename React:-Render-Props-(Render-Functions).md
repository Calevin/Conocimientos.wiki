El término [“render prop”](https://cdb.reacttraining.com/use-a-render-prop-50de598f11ce) se refiere a una técnica para compartir código entre componentes en React utilizando una propiedad cuyo valor es una función.

Un componente con una render prop toma una función que devuelve un elemento de React y lo llama en lugar de implementar su propia lógica de representación.
```jsx
<DataProvider render={data => (
  <h1>Hello {data.target}</h1>
)}/>
```

Las Render Props (Render Functions) son un poderoso patrón que nos permite entregar información de un componente a través de una función. Esto se logra proporcionando una función que retorna los componentes deseados con la información necesaria ya inyectada. Se trata de un enfoque muy valioso, pues nos permite crear componentes extremadamente flexibles sin tener que recurrir a prácticas más complejas como el uso intensivo de los contextos de React.

**NOTA**: Hay que priorizar los Custom Hooks para compartir lógica y reservar las Render Functions únicamente para casos donde necesites un control dinámico del renderizado que los hooks no faciliten de forma natural, o cuando trabajes con librerías que aún utilicen este patrón (como versiones antiguas de React Router o Formik).

### Links:
https://es.legacy.reactjs.org/docs/render-props.html