# Troubleshooting

## Port already in use

If you see an error like "bind: address already in use", it means port 8080 is occupied by another process. Try changing the port in main.go or kill the process using the port.

## Go not installed

Ensure Go is installed on your system. You can check by running `go version` in the terminal. If not installed, download and install Go from the official website.

## Wrong folder (go run outside project)

Make sure you are in the project directory when running `go run main.go`. The command should be executed from the directory containing main.go.
