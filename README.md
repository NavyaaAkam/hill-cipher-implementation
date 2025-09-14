# hill-cipher-implementation
# Hill Cipher (2x2) - Simple Implementation

# Function to create key matrix from a 4-letter key
def create_matrix(key):
    return [[ord(key[0]) - 65, ord(key[1]) - 65],
            [ord(key[2]) - 65, ord(key[3]) - 65]]

# Function to find modular inverse of determinant
def mod_inverse(a, m):
    a = a % m
    for x in range(1, m):
        if (a * x) % m == 1:
            return x
    raise ValueError("No modular inverse found!")

# Encryption
def encrypt(plaintext, key):
    key_matrix = create_matrix(key)
    ciphertext = ""

    # Pad plaintext if odd length
    if len(plaintext) % 2 != 0:
        plaintext += "X"

    for i in range(0, len(plaintext), 2):
        a = ord(plaintext[i]) - 65
        b = ord(plaintext[i + 1]) - 65
        # Matrix multiplication mod 26
        x = (key_matrix[0][0] * a + key_matrix[0][1] * b) % 26
        y = (key_matrix[1][0] * a + key_matrix[1][1] * b) % 26
        ciphertext += chr(x + 65) + chr(y + 65)

    return ciphertext

# Decryption
def decrypt(ciphertext, key):
    key_matrix = create_matrix(key)
    det = (key_matrix[0][0] * key_matrix[1][1] -
           key_matrix[0][1] * key_matrix[1][0]) % 26

    # Check determinant is valid
    if det == 0 or det % 2 == 0 or det % 13 == 0:
        raise ValueError("Invalid key: Determinant not coprime with 26")

    det_inv = mod_inverse(det, 26)

    # Adjugate matrix * det_inv mod 26
    adj = [[ key_matrix[1][1] * det_inv % 26, -key_matrix[0][1] * det_inv % 26],
           [-key_matrix[1][0] * det_inv % 26,  key_matrix[0][0] * det_inv % 26]]

    # Normalize values to [0,25]
    for i in range(2):
        for j in range(2):
            adj[i][j] = adj[i][j] % 26

    plaintext = ""
    for i in range(0, len(ciphertext), 2):
        a = ord(ciphertext[i]) - 65
        b = ord(ciphertext[i + 1]) - 65
        x = (adj[0][0] * a + adj[0][1] * b) % 26
        y = (adj[1][0] * a + adj[1][1] * b) % 26
        plaintext += chr(x + 65) + chr(y + 65)

    return plaintext

# Main program
if _name_ == "_main_":
    key = input("Enter a 4-letter key (e.g., HILL): ").upper()
    plaintext = input("Enter plaintext (CAPS only): ").upper()

    ciphertext = encrypt(plaintext, key)
    print("Ciphertext:", ciphertext)

    decrypted_text = decrypt(ciphertext, key)
    print("Decrypted Text:", decrypted_text.replace("X", ""))  # remove padding
