## Install curl if not installed
sudo apt install -y curl

##Download Microsoft public key
curl https://packages.microsoft.com/keys/microsoft.asc | gpg --dearmor > microsoft.gpg

## Install microsoft public key
sudo install -o root -g root -m 644 microsoft.gpg /etc/apt/trusted.gpg.d/

## Adding Edge Repository Stable Main
sudo sh -c 'echo "deb [arch=amd64] https://packages.microsoft.com/repos/edge stable main" > /etc/apt/sources.list.d/microsoft-edge-dev.list'

### Del microsoft repository encrypted key
sudo rm microsoft.gpg

## Installing Edge Stable
sudo apt -y update && sudo apt -y install microsoft-edge-stable