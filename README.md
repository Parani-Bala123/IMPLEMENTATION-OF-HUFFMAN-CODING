# Experiment 11: Implementation of Huffman Coding

### Name: Parani Bala M
### Reg.no: 212224230192
## Aim
To implement Huffman Coding for character frequency calculation and generate Huffman codes using a Huffman tree.

## Objectives
- To calculate the frequency of each character in an input string.
- To construct a Huffman tree based on character frequencies.
- To generate binary Huffman codes for each character.
- To display the generated Huffman codes.

## Algorithm
1. Initialize an input string.
2. Calculate the frequency of each character in the string.
3. Create nodes using the characters and their frequencies.
4. Sort the nodes based on frequency.
5. Select the two nodes with the smallest frequencies and combine them.
6. Repeat the process until a single Huffman tree is formed.
7. Generate binary codes by traversing the Huffman tree.
8. Display each character and its corresponding Huffman code.

## Program

```python
input_string = "huffman coding"  # Example input string
frequency = {}
for char in input_string:
    if char in frequency:
        frequency[char] += 1
    else:
        frequency[char] = 1

nodes = [[char, freq] for char, freq in frequency.items()]
while len(nodes) > 1:
    # Sort nodes based on frequency
    nodes = sorted(nodes, key=lambda x: x[1])

    # Pick two smallest nodes
    left = nodes.pop(0)
    right = nodes.pop(0)

    # Create a new node with combined frequency
    new_node = [[left, right], left[1] + right[1]]
    nodes.append(new_node)

# The final node is the Huffman tree
huffman_tree = nodes[0]

huffman_codes = {}

def generate_codes(tree, code=""):
    if isinstance(tree[0], str):  # If it's a leaf node
        huffman_codes[tree[0]] = code
    else:  # If it's an internal node, recurse
        generate_codes(tree[0][0], code + "0")
        generate_codes(tree[0][1], code + "1")

generate_codes(huffman_tree)

print("Character | Huffman Code")
print("-------------------------")
for char, code in huffman_codes.items():
    print(f"    {char}    |    {code}")
```

## Output:
<img width="1222" height="220" alt="image" src="https://github.com/user-attachments/assets/a56ab992-a62b-4127-bf4c-6b8adafb6ad2" />


## Result
Huffman Coding was implemented successfully. The character frequencies were calculated, a Huffman tree was constructed, and binary Huffman codes were generated and displayed.
