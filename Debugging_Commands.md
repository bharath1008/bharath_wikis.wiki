##  1-command to move images without labels

```
mkdir -p no_labels && find images -type f \( -iname "*.png" -o -iname "*.jpg" -o -iname "*.jpeg" \) -exec bash -c 'if [[ ! -f "labels/$(basename "${1%.*}.txt")" ]]; then mv "$1" no_labels/; fi' _ {} \;
```
##  2-command to create empty labels with images 

```
for img in images/*.{jpg,png}; do base=$(basename "$img" | cut -d. -f1); [[ ! -e labels/"$base".txt ]] && touch labels/"$base".txt; done
```
##  3-command to move labels without images

```
mkdir -p labels2 && ls ./labels/*.txt | while read -r label; do base=$(basename "$label" .txt); [ -f "./images/$base.jpg" ] || [ -f "./images/$base.png" ] || mv "$label" labels2/; done
```
##  4-command to move images with labels

```
mkdir -p ./images2 && find ./imagesc12_left \( -name "*.jpg" -o -name "*.png" \) -type f -exec sh -c 'base=$(basename "$1"); label="./labels_12/${base%.*}.txt"; if [ -f "$label" ]; then mv "$1" ./images2/; fi' sh {} \;
```

