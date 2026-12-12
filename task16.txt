#!/bin/bash

# SECURE NOTES APP
# Password Protected Notes using AES-256

FOLDER="$HOME/SecureNotes"

mkdir -p "$FOLDER"
chmod 700 "$FOLDER"

while true
do
    clear
    echo "================================="
    echo "        SECURE NOTES APP"
    echo "================================="
    echo "1. Create New Note"
    echo "2. View Note"
    echo "3. List All Notes"
    echo "4. Delete Note"
    echo "5. Exit"
    echo "================================="

    read -p "Enter your choice: " choice

    case $choice in

    1)
        read -p "Enter note name: " name

        if [[ ! "$name" =~ ^[a-zA-Z0-9_-]+$ ]]; then
            echo "Invalid note name!"
            read -p "Press Enter..."
            continue
        fi

        read -s -p "Set note password: " password
        echo

        if [ -z "$password" ]; then
            echo "Password cannot be empty!"
            read -p "Press Enter..."
            continue
        fi

        temp=$(mktemp)

        echo "Enter your note (Press CTRL+D to save):"
        cat > "$temp"

        if openssl enc -aes-256-cbc -salt -pbkdf2 \
            -iter 200000 -md sha256 \
            -in "$temp" \
            -out "$FOLDER/$name.enc" \
            -pass fd:3 3<<<"$password"; then
            chmod 600 "$FOLDER/$name.enc"
            echo "Note encrypted and saved successfully!"
        else
            echo "Encryption failed!"
        fi

        rm -f "$temp"
        unset password
        read -p "Press Enter..."
        ;;

    2)
        read -p "Enter note name: " name
        file="$FOLDER/$name.enc"

        if [ ! -f "$file" ]; then
            echo "Note not found!"
        else
            read -s -p "Enter password: " password
            echo

            openssl enc -d -aes-256-cbc -pbkdf2 \
                -iter 200000 -md sha256 \
                -in "$file" \
                -pass fd:3 3<<<"$password"

            if [ $? -ne 0 ]; then
                echo "Wrong password or corrupted note!"
            fi

            unset password
        fi

        read -p "Press Enter..."
        ;;

    3)
        echo "Saved Notes:"
        find "$FOLDER" -maxdepth 1 -type f -name "*.enc" \
            -printf "%f\n"
        read -p "Press Enter..."
        ;;

    4)
        read -p "Enter note name to delete: " name
        file="$FOLDER/$name.enc"

        if [[ "$name" =~ ^[a-zA-Z0-9_-]+$ ]] && [ -f "$file" ]; then
            read -p "Are you sure? (y/n): " confirm

            if [[ "$confirm" == "y" || "$confirm" == "Y" ]]; then
                rm -f -- "$file"
                echo "Note deleted!"
            fi
        else
            echo "Note not found!"
        fi

        read -p "Press Enter..."
        ;;

    5)
        echo "Exiting Secure Notes App..."
        unset password
        exit 0
        ;;

    *)
        echo "Invalid choice!"
        read -p "Press Enter..."
        ;;

    esac
done
