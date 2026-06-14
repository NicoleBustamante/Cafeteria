using System;
using System.ComponentModel.Design;
using System.Diagnostics;
using System.Linq.Expressions;

namespace MyApp
{
    internal class Program
    {
        static void Main(string[] args)
        {
            int azucar, cantidad;

            Console.Clear();

            Console.WriteLine(".:.Bienvenido a la maquina de cafe de Censa.:.");
            Thread.Sleep(1000);
            Console.WriteLine("..............................................");
            Console.WriteLine();
            Thread.Sleep(1000);
            Console.WriteLine("Favor ingresa un producto de la lista");
            Console.WriteLine();
            Thread.Sleep(1000);

            Console.WriteLine("Cafe");
            Console.WriteLine("Te");
            Console.WriteLine("Chocolate");
            Console.WriteLine("Milo");
            Console.WriteLine("Capuchino");
            Console.WriteLine("Expresso");
            Console.WriteLine("Agua caliente");
            Console.WriteLine("Leche");
            Console.WriteLine();

            string producto = Console.ReadLine();
            Console.WriteLine();
            Console.WriteLine("Preparando " + producto);
            Thread.Sleep(1000);
            Console.WriteLine();

            Console.WriteLine("Favor ingrese las cucharadas de azucar, si no quiere ingrese 0");
            Console.WriteLine();
            Console.WriteLine("Cantidad maxima de azucar 6 cucharadas");
            Console.WriteLine();
            azucar = int.Parse(Console.ReadLine());
            Console.WriteLine();
            Console.WriteLine("Procesando informacion...");
            Console.WriteLine();



            if (azucar <= 6)
            {

                azucar = azucar * 10;
                cantidad = 100 - azucar;
                Thread.Sleep(3000);


                switch (producto)
                {
                    case "Cafe":
                        Console.WriteLine("Tu delicioso " + producto + " se prepara," + " contiene " + cantidad + "%" + " de " + producto + " y " + azucar + "%" + " de azucar");
                        break;
                    case "Te":
                        Console.WriteLine("Tu delicioso " + producto + " se prepara," + " contiene " + cantidad + "%" + " de " + producto + " y " + azucar + "%" + " de azucar");
                        break;
                    case "Chocolate":
                        Console.WriteLine("Tu delicioso " + producto + " se prepara," + " contiene " + cantidad + "%" + " de " + producto + " y " + azucar + "%" + " de azucar");
                        break;
                    case "Milo":
                        Console.WriteLine("Tu delicioso " + producto + " se prepara," + " contiene " + cantidad + "%" + " de " + producto + " y " + azucar + "%" + " de azucar");
                        break;
                    case "Capuchino":
                        Console.WriteLine("Tu delicioso " + producto + " se prepara," + " contiene " + cantidad + "%" + " de " + producto + " y " + azucar + "%" + " de azucar");
                        break;
                    case "Expresso":
                        Console.WriteLine("Tu delicioso " + producto + " se prepara," + " contiene " + cantidad + "%" + " de " + producto + " y " + azucar + "%" + " de azucar");
                        break;
                    case "Agua caliente":
                        Console.WriteLine("Tu deliciosa " + producto + " se prepara");
                        break;
                    case "Leche":
                        Console.WriteLine("Tu deliciosa " + producto + " se prepara");
                        break;

                    default:
                        Console.WriteLine("el producto " + producto + "no existe");
                        break;
                }

            }
            else
            {
                Console.WriteLine("Cantidad de Azucar excesiva, no es posible preparar el producto");
                Console.WriteLine();
                Console.ReadKey();
            }

              Console.ReadKey();

        }
    }
}
