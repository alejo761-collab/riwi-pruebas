# Mi proceso en la prueba

## Aprendido
* cree todo el html y el css a mano, solo hay algunas paretes que intgre con IA MÁS ADELANTE DE LA BITACORA LAS DESTACO, primero tire todo el html y despues fui creadno las clases y creadno el css, aunque siento que no reutilice tanto las clases, lo que hice fue crear una clase para csi cualquier cosa.

* hasta el momento tengo que mejorar esa parte de recliclar mas las clases.
---
## cosas que hice con IA y sus prompts

* **Para que me tirara el root del css** le dije a la IA que me tirara el root ya que no lo vi necesario hacerlo maual

<img src="./assets/img/image.png">


* **TAmbien le dije de las mediaqueries, por falta de tiempo**

<img src="./assets/img/image-2.png">

 y esta fue su respuesta

 /* Tablet y pantallas medianas (desde 768px) */
@media (min-width: 768px) {
  .box-header {
    flex-direction: row;
    justify-content: space-between;
    align-items: center;
    padding: 1.25rem 2.5rem;
  }

  .nav-header ul {
    flex-direction: row;
    align-items: center;
    gap: 1.5rem;
    margin-top: 0;
  }

  .box-section1,
  .section-2,
  .section-3,
  .section-4 {
    padding: 2.5rem;
  }

  /* Hero centrado como en la imagen */
  .box-section1 {
    align-items: center;
    text-align: center;
  }

  .section1-div1 {
    max-width: 720px;
  }

  .section1-div2 {
    width: 100%;
    max-width: 520px;
  }

  /* Nosotros: texto izquierda, imagen derecha */
  .section-2 {
    grid-template-columns: 1.1fr 0.9fr;
    align-items: center;
    gap: 2.5rem;
  }

  /* Cómo funciona: título izquierda, lista derecha */
  .section-3 {
    flex-direction: row;
    justify-content: space-between;
    align-items: flex-start;
    gap: 3rem;
  }

  .section3-div-flex,
  .section3-dl-flex {
    flex: 1;
  }

  /* FAQ izquierda + boletín derecha */
  .section-4 {
    display: grid;
    grid-template-columns: 1.15fr 0.85fr;
    align-items: start;
    gap: 3rem;
  }
}

/* Escritorio (desde 1024px) */
@media (min-width: 1024px) {
  .box-header,
  .box-section1,
  .section-2,
  .section-3,
  .section-4 {
    max-width: 1200px;
    margin-inline: auto;
    padding: 3rem 2rem;
  }
}


* **Y por ultimo le dije que me tirara el carrusel ya que no me daba tiempon de hacerlo**

<img src="./assets/img/prom_carrusel.png">

---

<img src="./assets/img/prom_carrusel2.png">

--

<img src="./assets/img/prom_carrusel3.png">

---

<img src="./assets/img/prom_carrusel4.png">

---

<img src="./assets/img/prom_carrusel5.png">





