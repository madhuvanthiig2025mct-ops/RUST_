use std::io;
fn main() {
    let mut num1 = String::new();
    let mut num2 = String::new();
    let mut operator = String::new();

    println!("CALCULATOR");

    println!("Enter first number:");
    io::stdin().read_line(&mut num1).unwrap();

    println!("Enter an operator (+, -, *, /):");
    io::stdin().read_line(&mut operator).unwrap();

    println!("Enter second number:");
    io::stdin().read_line(&mut num2).unwrap();

    let a: f64 = num1.trim().parse().unwrap();
    let b: f64 = num2.trim().parse().unwrap();

    let result = match operator.trim() {
        "+" => a + b,
        "-" => a - b,
        "*" => a * b,
        "/" => {
            if b == 0.0 {
                println!("Cannot divide by zero!");
                return;
            }
            a / b
        }
        _ => {
            println!("Invalid operator!");
            return;
        }
    };

    println!("Result: {}", result);
}