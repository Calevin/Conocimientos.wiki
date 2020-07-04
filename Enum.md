## Definición
 Los Enums son un tipo especial de variable que nos permiten crear nuestras propias constanes. En otras palabras definimos todos los posibles valores para los enums en tiempo de compilación.

## ¿Cuando usarlos?
 Cuando sepamos todos los valores posibles con antelación. Por ejemplo en un juego de Ajedrez podemos usarlos para definir los tipos de piezas.

```Java
public enum BikeTires {
	MOUTAIN,
	ROAD,
	HYBRID,
	CYCLE_CROSS;
}
```
 Los enums se declaran **public static final**.

```Java
enum BikeTubes {
	MOUTAIN, ROAD, HYBRID, CYCLE_CROSS;
}

public class Bike {

	BikeTubes tubes;

	BikeTires tires;

	public Bike(BikeTubes tubes, BikeTires tires) {
		this.tires = tires;
		this.tubes = tubes;
	}

	public void replaceTires() {
		switch (tires) {
		case MOUTAIN:
			System.out.println("Replace Mountain Tires.");
			break;
		case ROAD:
			System.out.println("Replace Road Tires.");
			break;
		case HYBRID:
			System.out.println("Replace Hybrid Tires.");
			break;
		case CYCLE_CROSS:
			System.out.println("Replace Cycle Cross Tires.");
			break;
		default:
			System.out.println("We don't have that type.");
			break;
		}
	}

	public static void main(String[] args) {
		String str = "CYCLE_CROSS";
		Bike testBike = new Bike(BikeTubes.CYCLE_CROSS, BikeTires.valueOf(str));
		testBike.replaceTires();
	}

}
```

## Metodos
 Los enums tienen algunos metodos:

* values() retorna toso los valores
* ordinal() devuelve el indice de un enum
* valueOf() devuelve el valor

```Java
public enum GolfClubs {
	PUTTER, WEDGE, DRIVER, HYBRID;
	
	public static void main(String[] args) { 
		// Values
		for (GolfClubs club : GolfClubs.values()) {
		    System.out.println(club);
		}
		//Ordinal
		System.out.println(GolfClubs.DRIVER.ordinal());
		//ValueOf
		GolfClubs driver = GolfClubs.valueOf("DRIVER");
	  } 
}
```

 También se pueden crear metodos custom.

```Java
public enum GolfClubs {
	PUTTER(0), 
	WEDGE(9), 
	DRIVER(1), 
	HYBRID(3);
	
	private final int clubNumber;
	
	GolfClubs(int clubNumber) {
        this.clubNumber = clubNumber;
    }
    
    public int getClubNumber() {
        return this.clubNumber;
    }
}
```

## Java Enums en colecciones

```Java
public class EnumCollections {

	public static void main(String[] args) {

		EnumSet<BikeTires> enumSet = EnumSet.of(BikeTires.CYCLE_CROSS, BikeTires.HYBRID);

		EnumMap<GolfClubs, String> enumMap = new EnumMap<GolfClubs, String>(GolfClubs.class);
		enumMap.put(GolfClubs.PUTTER, "Ping putter");
		enumMap.put(GolfClubs.DRIVER, "Big Bertha");
		enumMap.put(GolfClubs.HYBRID, "4 Fairway Wood");

		String levelValue = enumMap.get(GolfClubs.DRIVER);

	}

}
```

[Java Enums, What a Special Type!](https://medium.com/datadriveninvestor/java-enums-what-a-special-type-276d27423a71)