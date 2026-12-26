Real, and measured. `ActiveRecord::Core` declares `present?` as its own `true`, not as the opposite of `blank?`, so for a model that declares `blank?` itself 8.1.4 answers `blank? == true`, `present? == true` and `presence == the record`. The overlay answered `present? == false` and `presence == nil`.

`Object#present?` now answers `true` for a record before falling through to `!blank?`, asked of the class as `blank?` above it asks. In #NEW.
