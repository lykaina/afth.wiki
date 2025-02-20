==ASCII-Sorted Core Instructions==

{| class="wikitable"
!Char
!Command Name
!Python-like Pseudo-code
|-
|<code>%</code>
|rmath_t_tl_mod
|t=t%tl
|-
|<code>*</code>
|rmath_t_tl_mul
|t=t*tl
|-
|<code>+</code>
|rmath_t_tl_add
|t=t+tl
|-
|<code>-</code>
|rcore_t_flipsign
|t=t*-1
|-
|<code>/</code>
|rmath_t_tl_idiv
|t=t//tl
|-
|<code><</code>
|rcore_t_shl
|t=t*2
|-
|<code>></code>
|rcore_t_shr
|t=t//2
|-
|<code>A</code>
|rcore_and_tl
|tl = tk AND tl
|-
|<code>B</code>
|rbarr_b_t_tl
|b[tl]=t
|-
|<code>C</code>
|rbarr_t_varnum_tl_b
|get varnum from t%4+1 chars in array b starting at index tl ; store varnum to t
|-
|<code>D</code>
|rbarr_var_b
|make new var with name (in varnum format) in b[t] and value of b[t+1]
|-
|<code>E</code>
|rmeta_t_var
|value of var with name (in varnum format) in t is stored to t.
|-
|<code>F</code>
|rcore_f_t
|tf=t
|-
|<code>G</code>
|rcore_g_t
|tg=t
|-
|<code>H</code>
|rcore_h_t
|th=t
|-
|<code>I</code>
|rcore_i_t
|ti=t
|-
|<code>J</code>
|rcore_jnz_a
|if(tk!=0) goto line# t
|-
|<code>K</code>
|rcore_k_t
|tk=t
|-
|<code>L</code>
|rcore_l_t
|tl=t
|-
|<code>M</code>
|rxtio_t_out_hex
|codeblock that outputs t as a base-16 int
|-
|<code>N</code>
|rcore_not_tl
|tl = NOT tl
|-
|<code>O</code>
|rcore_or_tl
|tl = tk OR tl
|-
|<code>P</code>
|rmath_t_tl_log
|t=math.floor(math.log(t,tl))
|-
|<code>Q</code>
|rcore_quit_ifkz
|if(tk==0) sys.exit(t)
|-
|<code>R</code>
|rxtra_t_randseed
|random.seed(t)
|-
|<code>S</code>
|rcore_s_t
|stack.append(t)
|-
|<code>T</code>
|rcore_s2_t
|stack2.append(t)
|-
|<code>U</code>
|rxtra_t_uptime_ns
|t=time.monotonic_ns()%1000000000
|-
|<code>W</code>
|rxtio_t_in_int
|codeblock that inputs a base-10 int and stores it to t
|-
|<code>X</code>
|rcore_xor_tl
|tl = tk XOR tl
|-
|<code>Y</code>
|rxtio_t_out_int
|codeblock that outputs t as a base-10 int
|-
|<code>Z</code>
|rcore_ztg
|if(t>0) tk=1; else tk=0
|-
|<code>^</code>
|rcore_t_inc
|t=t+1
|-
|<code>_</code>
|rcore_t_zero
|t=0
|-
|<code>a</code>
|rcore_and_tk
|tk = tk AND tl
|-
|<code>b</code>
|rbarr_t_b_tl
|t=b[tl]
|-
|<code>c</code>
|rbarr_t_wordnum_tl_b
|get wordnum from t%4+2 chars in array b starting at index tl ; store wordnum to t
|-
|<code>d</code>
|rbarr_word_b
|make new word with name (in wordnum form) in b[t] and valid chars starting at b[t+1] 
|-
|<code>e</code>
|rmeta_run_word_t
|runs word with name (in wordnum format) in t; t=(sum of return vals)%256 (usually 0). Note: any word whose code contains the char 'e' will not run properly here.
|-
|<code>f</code>
|rcore_t_f
|t=tf
|-
|<code>g</code>
|rcore_t_g
|t=tg
|-
|<code>h</code>
|rcore_t_h
|t=th
|-
|<code>i</code>
|rcore_t_i
|t=ti
|-
|<code>j</code>
|rcore_jnz_r
|if(tk!=0) goto line# (line+t)
|-
|<code>k</code>
|rcore_t_k
|t=tk
|-
|<code>l</code>
|rcore_t_l
|t=tl
|-
|<code>m</code>
|rxtio_t_in_hex
|codeblock that inputs a base-16 int and stores it to t
|-
|<code>n</code>
|rcore_not_tk
|tk = NOT tk
|-
|<code>o</code>
|rcore_or_tk
|tk = tk OR tl
|-
|<code>p</code>
|rmath_t_tl_pow
|t=math.floor(pow(t,tl))
|-
|<code>q</code>
|rcore_quit
|sys.exit(t)
|-
|<code>r</code>
|rxtra_t_randint
|t=random.randint(0,t-1)
|-
|<code>s</code>
|rcore_t_s
|t=stack.pop()
|-
|<code>t</code>
|rcore_t_s2
|t=stack2.pop()
|-
|<code>u</code>
|rxtra_t_uptime_s
|t=math.floor(time.monotonic())
|-
|<code>v</code>
|rcore_t_dec
|t=t-1
|-
|<code>w</code>
|rxtio_t_in_char
|t=sys.stdin.read(1)
|-
|<code>x</code>
|rcore_xor_tk
|tk = tk XOR tl
|-
|<code>y</code>
|rxtio_t_out_char
|sys.stdout.write(t)
|-
|<code>z</code>
|rcore_zte
|if(t==0) tk=1; else tk=0
|-
|<code>&#124;</code>
|rcore_t_abs
|t=abs(t)
|}
