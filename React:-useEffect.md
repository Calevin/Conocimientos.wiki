Los efectos en React.js son una herramienta crucial para manejar lógicas complicadas, como consultas a APIs o procesos que pueden retrasarse. Estas operaciones deben ejecutarse únicamente cuando es estrictamente necesario, evitando que se repitan en cada renderización del componente. Los efectos permiten encapsular estas lógicas para que se ejecuten sólo una vez, por ejemplo, al primer render. Así mejora la eficiencia y rendimiento de nuestras aplicaciones.

### Ejemplo
```jsx
function ComponenteEjemplo() {
  const [data, setData] = React.useState(null);
  const [loading, setLoading] = React.useState(true);

  useEffect(() => {
    async function fetchData() {
      try {
        let response = await fetch('https://api.example.com/data');
        let result = await response.json();
        setData(result);
        setLoading(false);
      } catch (error) {
        console.error("Error al cargar los datos", error);
        setLoading(false);
      }
    }
    fetchData();
  }, []);

  if (loading) return <p>Cargando...</p>;
  return <div>{data ? data.message : "Error al cargar información"}</div>;
}
```

## ¿Cómo influye el array de dependencias?
El array de dependencias dentro de useEffect decide si el efecto debe ejecutarse después de cada render o sólo bajo ciertas condiciones. Si se proporciona un array vacío, el efecto se ejecuta únicamente una vez, al montar el componente:

Si incluimos dependencias, el efecto se ejecutará cada vez que las dependencias cambien: