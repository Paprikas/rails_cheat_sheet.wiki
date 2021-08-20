# Check duplicated records

`User.select(:email).group(:email).having("count(*) > 1").size`