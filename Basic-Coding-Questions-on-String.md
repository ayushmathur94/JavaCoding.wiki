How do you reverse a string in Java?



<pre>
public String reverseString(String str) {
  StringBuilder sb = new StringBuilder(str);
  return sb.reverse().toString();
}

</pre>


----------------------

How do you check if a string is a palindrome (i.e., reads the same backward and forward)?
<pre>
public boolean isPalindrome(String str) {
  StringBuilder sb = new StringBuilder(str);
  return sb.reverse().toString().equals(str);
}
</pre>

----------------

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


--------------------

How do you find the first non-repeating character in a string?

<pre>
public char firstNonRepeatingChar(String str) {
  int[] count = new int[256];
  for (int i = 0; i < str.length(); i++) {
    count[str.charAt(i)]++;
  }
  for (int i = 0; i < str.length(); i++) {
    if (count[str.charAt(i)] == 1) {
      return str.charAt(i);
    }
  }
  return '\0';
}
</pre>
-----------------------------------
How do you remove duplicates from a string?

<pre>
public String removeDuplicates(String str) {
  StringBuilder sb = new StringBuilder();
  Set<Character> set = new HashSet<>();
  for (int i = 0; i < str.length(); i++) {
    char c = str.charAt(i);
    if (!set.contains(c)) {
      set.add(c);
      sb.append(c);
    }
  }
  return sb.toString();
}


</pre>


