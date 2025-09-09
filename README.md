# _EMPLOYEES-OU

# ----- Edit these Variables for your own Use Case -----
$PASSWORD_FOR_USERS = "Password1"
$NUMBER_OF_ACCOUNTS_TO_CREATE = 750
$OU_NAME = "_EMPLOYEES"
# ------------------------------------------------------ #

# Get the domain DN
$DomainDN = (Get-ADDomain).DistinguishedName
$OU_PATH = "OU=$OU_NAME,$DomainDN"

# Check if the OU exists
if (-not (Get-ADOrganizationalUnit -LDAPFilter "(distinguishedName=$OU_PATH)" -ErrorAction SilentlyContinue)) {
    Write-Host "OU '$OU_NAME' not found. Creating it now..." -ForegroundColor Yellow
    New-ADOrganizationalUnit -Name $OU_NAME -Path $DomainDN
    Write-Host "OU '$OU_NAME' created successfully." -ForegroundColor Green
} else {
    Write-Host "OU '$OU_NAME' already exists." -ForegroundColor Green
}

# Function to generate random names
Function Generate-RandomName {
    $consonants = @('b','c','d','f','g','h','j','k','l','m','n','p','q','r','s','t','v','w','x','z')
    $vowels = @('a','e','i','o','u','y')
    $nameLength = Get-Random -Minimum 3 -Maximum 7
    $name = ""

    for ($i = 0; $i -lt $nameLength; $i++) {
        if ($i % 2 -eq 0) {
            $name += Get-Random -InputObject $consonants
        } else {
            $name += Get-Random -InputObject $vowels
        }
    }

    return $name.Substring(0,1).ToUpper() + $name.Substring(1)
}

# Convert password once
$password = ConvertTo-SecureString $PASSWORD_FOR_USERS -AsPlainText -Force

# Create users
for ($count = 1; $count -le $NUMBER_OF_ACCOUNTS_TO_CREATE; $count++) {
    $firstName = Generate-RandomName
    $lastName = Generate-RandomName
    $username = "$firstName.$lastName"

    Write-Host "Creating user: $username" -ForegroundColor Cyan

    New-ADUser `
        -GivenName $firstName `
        -Surname $lastName `
        -Name $username `
        -DisplayName $username `
        -UserPrincipalName "$username@$(Get-ADDomain).DNSRoot" `
        -SamAccountName $username `
        -AccountPassword $password `
        -PasswordNeverExpires $true `
        -Path $OU_PATH `
        -Enabled $true `
        -ErrorAction Stop
}

Write-Host "All $NUMBER_OF_ACCOUNTS_TO_CREATE users created successfully in $OU_PATH." -ForegroundColor Green
