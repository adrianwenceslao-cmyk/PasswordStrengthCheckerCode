using System;
using System.Linq;

class Program
{
    static void Main()
    {
        Console.Write("Enter password: ");
        string password = Console.ReadLine();

        int length = password.Length;
        int charset = 0;

        if (password.Any(char.IsLower)) charset += 26;
        if (password.Any(char.IsUpper)) charset += 26;
        if (password.Any(char.IsDigit)) charset += 10;
        if (password.Any(ch => !char.IsLetterOrDigit(ch))) charset += 32;

        if (length == 0 || charset == 0)
        {
            Console.WriteLine("\nEnter a valid password.");
            return;
        }

        double combinations = Math.Pow(charset, length);
        double attemptsPerSecond = 1_000_000_000;
        double seconds = combinations / attemptsPerSecond;

        Console.WriteLine("\n--- PASSWORD STRENGTH ANALYSIS ---");
        Console.WriteLine("Length: " + length);
        Console.WriteLine("Character Set: " + charset);
        Console.WriteLine("Combinations: " + combinations.ToString("N0"));
        Console.WriteLine("Time (seconds): " + seconds.ToString("N0"));

        Console.Write("\nStrength: ");

        if (seconds < 1)
            Console.WriteLine("Very Weak");
        else if (seconds < 60)
            Console.WriteLine("Weak");
        else if (seconds < 3600)
            Console.WriteLine("Moderate");
        else if (seconds < 86400)
            Console.WriteLine("Strong");
        else
            Console.WriteLine("Very Strong");

        Console.WriteLine("\nPress any key to exit...");
        Console.ReadKey();
    }
}
