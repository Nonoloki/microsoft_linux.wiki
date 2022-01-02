## Downloading Microsoft Public Key and adding Key
curl https://packages.microsoft.com/keys/microsoft.asc | sudo apt-key add -
## Adding Repository
sudo sh -c 'echo "deb [arch=amd64] https://packages.microsoft.com/repos/ms-teams stable main" > /etc/apt/sources.list.d/teams.list'

## Updating APT repositories
sudo apt -y update

## Installing Teams
sudo apt -y install teams