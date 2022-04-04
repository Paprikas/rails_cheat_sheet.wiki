If using `datetime` for sorting, like 
```ruby
Post.order(updated_at: desc)
```
Consider adding index to it.

If using multiple columns - create corresponding indices with sorting