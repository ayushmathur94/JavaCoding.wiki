

How do you check if two strings are anagrams (i.e., contain the same characters in a different order)?

<pre>

public boolean areAnagrams(String str1, String str2) {
  char[] char1 = str1.toCharArray();
  char[] char2 = str2.toCharArray();
  Arrays.sort(char1);
  Arrays.sort(char2);
  return Arrays.equals(char1, char2);
}

</pre>

/// anagram without using arrays.sort

<pre>
public boolean areAnagrams(String str1, String str2) {
  // If the strings have different lengths, they cannot be anagrams
  if (str1.length() != str2.length()) {
    return false;
  }
  // Initialize an array of integers to keep track of the frequency of each character in the strings
  int[] count = new int[256];
  // Iterate over the first string and increment the count for each character
  for (int i = 0; i < str1.length(); i++) {
    count[str1.charAt(i)]++;
  }
  // Iterate over the second string and decrement the count for each character
  for (int i = 0; i < str2.length(); i++) {
    count[str2.charAt(i)]--;
    // If the count for any character becomes negative, the strings are not anagrams
    if (count[str2.charAt(i)] < 0) {
      return false;
    }
  }
  // If the function reaches this point, the strings are anagrams
  return true;
}
</pre>


The logic of the above program :

Check if the two input strings have different lengths. If they do, they cannot be anagrams and the function returns false.

Initialize an array of integers called count with a length of 256. This array will be used to keep track of the frequency of each character in the strings.

Iterate over the first string and increment the count for each character using the charAt() method.

Iterate over the second string and decrement the count for each character using the charAt() method. If the count for any character becomes negative, the strings are not anagrams and the function returns false.

If the function reaches this point, the strings are anagrams and the function returns true.






Here are five examples of anagram strings:

"listen" and "silent"
"evil" and "live"
"school master" and "the classroom"
"funeral" and "real fun"
"dormitory" and "dirty room"
An anagram is a word or phrase formed by rearranging the letters of another word or phrase. In the above examples, each pair of strings is an anagram because they contain the same letters, just in a different order.



// using hashmap
<pre>
import java.util.HashMap;

public class AnagramChecker {
  public static boolean areAnagrams(String str1, String str2) {
    // Convert the strings to lowercase and remove all non-alphabetic characters
    str1 = str1.toLowerCase().replaceAll("[^a-z]", "");
    str2 = str2.toLowerCase().replaceAll("[^a-z]", "");
    // Check if the strings have different lengths
    if (str1.length() != str2.length()) {
      return false;
    }
    // Initialize a hash map to store the frequency of each character in the first string
    HashMap<Character, Integer> map = new HashMap<>();
    // Iterate over the first string and increment the count for each character
    for (int i = 0; i < str1.length(); i++) {
      char c = str1.charAt(i);
      map.put(c, map.getOrDefault(c, 0) + 1);
    }
    // Iterate over the second string and decrement the count for each character
    for (int i = 0; i < str2.length(); i++) {
      char c = str2.charAt(i);
      // If the count for any character becomes negative, the strings are not anagrams
      if (map.getOrDefault(c, 0) <= 0) {
        return false;
      }
      map.put(c, map.get(c) - 1);
    }
    // If the function reaches this point, the strings are anagrams
    return true;
  }
}
</pre>