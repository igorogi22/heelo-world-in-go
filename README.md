# Hello Go

A simple "Hello, World!" program written in Go.

## Description

This is a basic Go program that demonstrates the fundamental structure of a Go application. It prints "Hello, World!" to the console.

## Prerequisites

- Go 1.23.4 or later installed on your system
- You can download Go from [https://golang.org/dl/](https://golang.org/dl/)

## Project Structure

```
hello-go/
├── go.mod          # Go module file
├── hello.go        # Main program file
└── README.md       # This documentation file
```

## How to Run

### Option 1: Using `go run`
```bash
go run hello.go
```

### Option 2: Build and run
```bash
# Build the executable
go build hello.go

# Run the executable
./hello
```

### Option 3: Install and run
```bash
# Install the program
go install

# Run from anywhere (if your GOPATH/bin is in your PATH)
hello
```

## Expected Output

```
Hello, World!
```

## Code Explanation

The program consists of:

1. **Package declaration**: `package main` - indicates this is an executable program
2. **Import statement**: `import "fmt"` - imports the formatting package for printing
3. **Main function**: `func main()` - the entry point of the program
4. **Print statement**: `fmt.Println("Hello, World!")` - prints the message to standard output

## Learning Resources

- [Go Official Documentation](https://golang.org/doc/)
- [Go by Example](https://gobyexample.com/)
- [Effective Go](https://golang.org/doc/effective_go.html)

## License

This project is for educational purposes.
