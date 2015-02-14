Ruby is about programmer joy.

Yukihiro Matsumoto, the creator of the Ruby programming language

Its not a perfect language

> Instead of emphasizing the what, I want to emphasize the how part: how we feel while programming. That's Ruby's main difference from other language designs. I emphasize the feeling, in particular, how I feel using Ruby. I didn't work hard to make Ruby perfect for everyone, because you feel differently from me. No language can be perfect for everyone.

### What makes Ruby unique?

- Brevity Beauty and Genius
- It's got Rails :)
- 
- RubyGems - extend the capability of language to surprisingly pleasant levels
- A vibrant community that is always sharing the latest in ruby with minimum barriers
- Ease of metaprogramming - and extending the language to create DSLs
- Minimum of boilerplate stuff coding and management of configuration

```ruby
    "hello world"
```

### The Genius of Ruby

```ruby
File.open("report.pdf", "w") do |file_handle|
  file_handle.write(report)
end
```

```ruby
File.open("report.pdf", "w") do |file_handle|
  puts "4 is even" if 4.even?
end
```