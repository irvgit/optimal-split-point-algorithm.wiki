# optimal split point algorithm
Welcome to the optimal-split-point-algorithm wiki!

# About:
Determines the optimal split point of a range.

This library is:
- Single header only
- No external dependency
- Lightweight
- Portable
- Tiny
- Entirely constexpr
- Versatile (works generically with ranges)
- Free from any namespace/ADL polution
- Free from any preprocessor, codegen, or hacks.
- Free from any nested errors (everything is strictly restraint)
- Free from any warnings (even with all -Wflags set).

# Example
```cpp
auto optimally_split_dynamic_deflate_block     = osp::optimal_binary_split(lz77_tokens, calculate_dynamic_block_size);       // subrange pair
auto optimal_dynamic_deflate_block_split_point = osp::optimal_binary_split_point(lz77_tokens, calculate_dynamic_block_size); // split point iterator
```

# Documentation

## osp::efficient_binary_split_point
###### Defined in header "optimal_split_point.hpp"

### Call Signature
(1)
```cpp
    template <
        std::input_iterator                    tp_input_iterator_t,
        std::sentinel_for<tp_input_iterator_t> tp_sentinel_iterator_t,
        typename                               tp_cost_operation_t,
        typename                               tp_sum_operation_t   = std::plus<>,
        typename                               tp_comp_operation_t  = std::ranges::less,
        typename                               tp_cost_projection_t = std::identity,
        typename                               tp_sum_projection_t  = std::identity,
        typename                               tp_comp_projection_t = std::identity
    >
    requires (
        binary_splitable<
            tp_input_iterator_t,
            tp_sentinel_iterator_t,
            tp_cost_operation_t,
            tp_sum_operation_t,
            tp_comp_operation_t,
            tp_cost_projection_t,
            tp_sum_projection_t,
            tp_comp_projection_t
        >
    )
    auto constexpr operator()[[nodiscard]] (
        tp_input_iterator_t    p_first,
        tp_sentinel_iterator_t p_last,
        tp_cost_operation_t    p_cost_operation,
        tp_sum_operation_t     p_sum_operation   = {},
        tp_comp_operation_t    p_comp_operation  = {},
        tp_cost_projection_t   p_cost_projection = {},
        tp_sum_projection_t    p_sum_projection  = {},
        tp_comp_projection_t   p_comp_projection = {}
    )
    const
    -> tp_input_iterator_t;
```
(2)
```cpp
    template <
        std::ranges::input_range tp_input_range_t,
        typename                 tp_cost_operation_t,
        typename                 tp_sum_operation_t   = std::plus<>,
        typename                 tp_comp_operation_t  = std::ranges::less,
        typename                 tp_cost_projection_t = std::identity,
        typename                 tp_sum_projection_t  = std::identity,
        typename                 tp_comp_projection_t = std::identity
    >
    requires (
        binary_splitable<
            std::ranges::iterator_t<tp_input_range_t>,
            std::ranges::sentinel_t<tp_input_range_t>,
            tp_cost_operation_t,
            tp_sum_operation_t,
            tp_comp_operation_t,
            tp_cost_projection_t,
            tp_sum_projection_t,
            tp_comp_projection_t
        >
    )
    auto constexpr operator()[[nodiscard]] (
        tp_input_range_t&&   p_range,
        tp_cost_operation_t  p_cost_operation,
        tp_sum_operation_t   p_sum_operation   = {},
        tp_comp_operation_t  p_comp_operation  = {},
        tp_cost_projection_t p_cost_projection = {},
        tp_sum_projection_t  p_sum_projection  = {},
        tp_comp_projection_t p_comp_projection = {}
    )
    const
    -> std::ranges::iterator_t<tp_input_range_t>;
```

### Description
Finds the optimal split point of a range.

### Parameters
1)   **p_first, p_last**      - the iterator-sentinel pair defining the range

2)   **p_range**              - the range of elements to examine

1,2) **p_cost_operation**  - unary operation callable object that yields the subrange cost when invoked with any of the following subranges `{first, last}`, `{first, it}`, `{it, last}`

1,2) **p_sum_operation**   - binary operation callable object that yields the cost sum of `a`(*left subrange cost*) `b`(*right subrange cost*)

1,2) **p_comp_operation**  - binary predicate callable object that yields `true` if `a`(*current subrange cost*) is better than `b`(*best cost so far*), otherwise `false`.

1,2) **p_cost_projection** - projection to apply to the subrange before invoking `p_cost_operation`

1,2) **p_sum_projection**  - projection to apply to the subrange costs before invoking `p_sum_operation`

1,2) **p_comp_projection** - projection to apply to the invocation result of `p_cost_operation` before invoking `p_comp_operation`

### Return value
1,2) Iterator to the split point, containing one of the following values:
- **success**: `it` defining the end of the first partition and the start of the second partition
- **failure**: `last` defining no best split was found

### Template parameters:
1,2) **tp_downscaling**          - extra stride in which to step by

1,2) **tp_disable_backtracking** - (optional) flag to disable backtracking the last `tp_downscaling` stride step to the most efficient point
    
### Notes:
- Increasing `tp_downscaling` will increase performance however will decrease efficiency.


- `tp_disable_backtracking` is redundant if the condition `(!tp_disable_backtracking && tp_downscaling && std::bidirectional_iterator<tp_input_iterator_t>)` is true

- If `tp_downscaling` is zero, the use of `optimal_binary_split_point` would be more elegant.

___
## osp::efficient_binary_split
###### Defined in header "optimal_split_point.hpp"

### Description
Finds the range's optimal split point and produces a subrange pair defining the partition.

Same as `osp::efficient_binary_split`, except from:

### Return value
```cpp
    std::pair<
        std::ranges::subrange<
            tp_input_iterator_t,
            tp_input_iterator_t
        >,
        std::ranges::subrange<
            tp_input_iterator_t,
            tp_sentinel_iterator_t
        >
    >
```

___
## osp::optimal_binary_split_point
###### Defined in header "optimal_split_point.hpp"

Same as `osp::efficient_binary_split_point`, except from:

### Template parameters
None

___
## osp::optimal_binary_split
###### Defined in header "optimal_split_point.hpp"

Same as `osp::efficient_binary_split`, except from:

### Template parameters
None

___
## osp::to_split_point
###### Defined in header "optimal_split_point.hpp"

### Call Signature
(1)
```cpp
    template <
        subrange tp_subrange1_t,
        subrange tp_subrange2_t
    >
    auto constexpr operator()[[nodiscard]] (
        tp_subrange1_t p_partition_left,
        tp_subrange2_t p_partition_right
    )
    const
    -> std::ranges::sentinel_t<tp_subrange1_t>;
```
(2)
```cpp
    template <subrange_pair tp_subrange_pair_t>
    auto constexpr operator()[[nodiscard]] (tp_subrange_pair_t&& p_partition)
    const
    -> std::ranges::sentinel_t<typename std::remove_cvref_t<tp_subrange_pair_t>::first_type>;
```

### Description
Converts a subrange pair defining the partition into an iterator defining the split point

### Parameters
1)   **p_partition_left, p_partition_right** - the subrange pair defining the partition

2)   **p_partition**                         - the subrange pair

### Return value
1,2) Iterator to the split point

___
## osp::to_partition
###### Defined in header "optimal_split_point.hpp"

### Call Signature
(1)
```cpp
    template <
        std::input_iterator                     tp_input_iterator1_t,
        std::sentinel_for<tp_input_iterator1_t> tp_sentinel_iterator_t,
        std::input_iterator                     tp_input_iterator2_t
    >
    requires (
        std::sentinel_for<
            tp_input_iterator2_t,
            tp_sentinel_iterator_t
        >
    )
    auto constexpr operator()[[nodiscard]] (
        tp_input_iterator1_t   p_first,
        tp_sentinel_iterator_t p_last,
        tp_input_iterator2_t   p_split_point
    )
    const
    -> std::pair<
        std::ranges::subrange<
            tp_input_iterator1_t,
            tp_input_iterator2_t
        >,
        std::ranges::subrange<
            tp_input_iterator2_t,
            tp_sentinel_iterator_t
        >
    >;
```
(2)
```cpp
    template <
        std::ranges::input_range tp_input_range_t,
        std::input_iterator      tp_input_iterator_t
    >
    requires (
        std::sentinel_for<
            tp_input_iterator_t,
            std::ranges::sentinel_t<tp_input_range_t>
        >
    )
    auto constexpr operator()[[nodiscard]] (
        tp_input_range_t&&  p_range,
        tp_input_iterator_t p_split_point
    )
    const
    -> std::pair<
        std::ranges::subrange<
            std::ranges::iterator_t<tp_input_range_t>,
            tp_input_iterator_t
        >,
        std::ranges::subrange<
            tp_input_iterator_t,
            std::ranges::sentinel_t<tp_input_range_t>
        >
    >;
```

### Description
Converts an iterator defining the split point into a subrange pair defining the partition

### Parameters
1)   **p_first, p_last** - the iterator-sentinel pair defining the range

2)   **p_range**         - the range corresponding to the split point iterator `p_split_point`

1,2) **p_split_point**   - the iterator defining the split point corresponding to the range `p_range`

### Return value
1,2) Subrange pair defining the partition

___
## osp::binary_splitable
###### Defined in header "optimal_split_point.hpp"

```cpp
    template <
        typename tp_input_iterator_t,
        typename tp_sentinel_iterator_t,
        typename tp_cost_operation_t,
        typename tp_sum_operation_t,
        typename tp_comp_operation_t,
        typename tp_cost_projection_t,
        typename tp_sum_projection_t,
        typename tp_comp_projection_t
    >
    concept binary_splitable = std::predicate<
        tp_comp_operation_t,
        std::invoke_result_t<
            tp_comp_projection_t,
            std::invoke_result_t<
                tp_sum_operation_t,
                std::invoke_result_t<
                    tp_sum_projection_t,
                    std::invoke_result_t<
                        tp_cost_operation_t,
                        std::invoke_result_t<
                            tp_cost_projection_t,
                            std::ranges::subrange<
                                tp_input_iterator_t,
                                tp_input_iterator_t
                            >
                        >
                    >
                >,
                std::invoke_result_t<
                    tp_sum_projection_t,
                    std::invoke_result_t<
                        tp_cost_operation_t,
                        std::invoke_result_t<
                            tp_cost_projection_t,
                            std::ranges::subrange<
                                tp_input_iterator_t,
                                tp_sentinel_iterator_t
                            >
                        >
                    >
                >
            >
        >,
        std::invoke_result_t<
            tp_cost_operation_t,
            std::invoke_result_t<
                tp_cost_projection_t,
                std::ranges::subrange<
                    tp_input_iterator_t,
                    tp_sentinel_iterator_t
                >
            >
        >
    >;
```

### Description
specifies the requirements for the binary split algorithms

### Semantic requirements
`binary_splitable` is modeled only if all concepts it subsumes are modeled