Welcome to the taller1 wiki!
import java.text.DecimalFormat

fun main() {
    var opcion  = 0
    println("digite la opcion")
    println("""
        1. Direccion
        2. Salario
        3. Perimetro Circulo
        4. Problema Transporte
    """.trimIndent())
    opcion = readln().toInt()

    while (opcion in 1..4){
        if (opcion == 1) {
            println("Digite el nombre de la calle")
            var calle = readln().toString()
            println("Digite el nombre de la ciudad")
            var ciudad = readln().toString()
            println("digite el estado o provincia")
            var estado = readln().toString()
            println("Digite el pais")
            var pais = readln().toString()
            println("Digite el codigo postal")
            var cod = readln().toString()
            println("""
                su direccion es $calle, $ciudad, $estado, $pais, con dodigo postal $cod
            """.trimIndent())
            opcion = 5
        }

        else if (opcion == 2) {
            println("Digite su salario mensula bruto")
            var salario = readln().toInt()
            println("digite el porcentaje impuesto que paga por mes")
            var impu = readln().toDouble() / 100

            var impuTotal = salario * impu
            var netoMes = salario - impuTotal

            var impuAnual = impuTotal * 12
            var salAnual = salario * 12

            var netoAnual = salAnual - impuAnual

            println(" Su salario neto mensual es " + DecimalFormat("#.##").format(netoMes))
            println("Su salario neto anual es " + DecimalFormat("#.##").format(netoAnual))
            println("Sus impuestos al mes son " + DecimalFormat("#.##").format(impuTotal))
            println("Sus impuestos anuales son " + DecimalFormat("#.##").format(impuAnual))
            opcion = 5

        }

        else if (opcion == 3){
            println("Digite el radio del circulo")
            var radio = readln().toDouble()
            fun area(){
                var area :Double
                area = Math.PI * Math.pow(radio, 2.0)
                println("El area del circulo en cm es " + DecimalFormat("#.##").format(area))
                println("El area del circulo en pulgadas es: " + DecimalFormat("#.##").format(area * 0.393701))
            }

            fun circunferencia(){

                var p :Double
                p = 2 * Math.PI * radio
                println("La circunferencia del circulo en cm es " + DecimalFormat("#.##").format(p))
                println("La circunferencia del circulo en cm es " + DecimalFormat("#.##").format(p * 0.393701))
            }
            opcion = 5
            area()
            circunferencia()

        }
        else if (opcion == 4){
            println("Aun no esta!!")
        }
    }

}