<!-- claude-projects-attribution: {"github_login":"kieranklaassen"} -->

Follow-up to #3077. It answers the three code remarks the review left on it, one of which @dai199 offered to whoever got there first, and says why the fourth stands.

Two of them are faults #3077 itself introduced. The third is older than it.

## The question goes to the class

The record arm asked the value: `value.is_a?(::ActiveRecord::Base)`. `is_a?` is a method. An app may answer it as it likes, and a `BasicObject` does not have one at all. Rails asks neither, because `ActiveRecord::Core` declares the predicates and the question never arises there; for a value that lies about its class Rails answers from `empty?`, as it does for anything else.

So all three predicates ask the class, as the `case` arms above them already do:

```ruby
if defined?(::ActiveRecord::Base) && ::ActiveRecord::Base === value
```

Measured on 8.1.4, for `class Liar; def is_a?(k) = true; def empty? = true; end`:

| | `Liar.new.blank?` |
| --- | --- |
| Rails | `true` |
| #3077 | `false` |
| here | `true` |

A real record still answers `false`, and a `BasicObject` carrying `empty?` is now reached by the generic arm's `respond_to?`, which is where it was before #3077 and raises there as it always has.

## `present?` is Core's own `true`

The overlay's `Object#present?` was `!blank?`, and a model may declare `blank?` — a null object's, say. `ActiveRecord::Core` declares `present?` as its own `true`, not as that opposite, so in Rails such a record is blank AND present:

```ruby
class Hidden < ApplicationRecord
  def blank? = true
end
```

| | `blank?` | `present?` | `presence` |
| --- | --- | --- | --- |
| Rails 8.1.4 | `true` | `true` | the record |
| #3077's overlay | `true` | `false` | `nil` |
| here | `true` | `true` | the record |

`Hidden#blank?` is the app's and is dispatched to; `present?` is answered above it.

## A model's own `empty?` is not the record's answer

This is the one @dai199 offered, and it predates #3077: `classify` grounded a record through `own_empty`, so the `empty?` a model declares for ITSELF answered its blankness.

```ruby
class Article < ApplicationRecord
  def empty? = true
end
```

| | `article.blank?` | `article.present?` | `find_by(...).blank?` |
| --- | --- | --- | --- |
| Rails 8.1.4 | `false` | `true` | `false` |
| main today | `article.empty?` → `true` | `!(article.empty?)` → `false` | `article.nil? \|\| article.empty?` → `true` |
| here | `false` | `true` | `false` |

A record is not a container, whatever it answers. Only a `blank?` or `present?` the model declares, or inherits, is dispatched to, which is what `declared_above` and `chain_declares` already decide.

## Cases

- `emit_and_run::relation_finds_in_a_block::a_models_own_empty_is_not_the_records_answer` — the model's own `empty?`, read through `blank?`, `present?` and a nilable `find_by`.
- `object_blank` — a value that lies about `is_a?` and carries `empty?`, in the matrix beside the one that only lies.
- `activesupport_core_ext::a_record_answers_the_predicates_itself_in_every_runtime_form` — the shared predicate and the overlay loaded in turn, read against Rails' own answers for the same values, which it reads before loading either. On #3077's runtime it fails at the first of them.

The CRuby replacement of the shared predicate carries the same change. It cannot be loaded beside real ActiveSupport, since it reopens the emitted tree's own `HashWithIndifferentAccess`, so the emitted cases cover it where it is actually used.

## What is left

The fourth remark, the included-module gap, is older than all of this and stands: both ancestor walks follow `parent`, so a `blank?` declared in a module a model includes is not dispatched to. `ClassInfo.includes` and `LibraryClass.includes` carry what it would take. It wants a change of its own, with its own cases.
